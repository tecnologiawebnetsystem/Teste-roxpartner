A minha solução para este desafio técnico de Desenvolvedor. 
Um lojista precisa controlar o fluxo de caixa do dia a dia — registrando créditos e débitos, e quer um relatório com o saldo consolidado de cada dia. 

O que este projeto faz???

Gestão de lançamentos financeiros — permite registrar créditos e débitos e consultar os lançamentos de uma data.
Saldo diário consolidado — a partir dos lançamentos, calcula e disponibiliza o saldo (créditos, débitos e saldo final) de cada dia, seja para uma data específica ou para um intervalo de datas.

Como rodar o projeto???

Preparei duas formas de rodar:

- Opção 1 — Docker Compose (a mais simples, recomendo essa)

Você só precisa ter o Docker e o Docker Compose instalados. Depois disso, um único comando na raiz do repositório:

---- docker compose up --build


Esse comando vai subir dois serviços: o banco de dados PostgreSQL e a API. 
Daí não precisa criar tabela nenhuma manualmente — a própria aplicação aplica as migrations do banco automaticamente ao iniciar.

- API: http://localhost:8080
- Swagger (documentação interativa): http://localhost:8080/swagger

-  Opção 2 — Rodando localmente com o .NET SDK

Se preferir rodar direto na sua máquina, você vai precisar do .NET 8 SDK instalado e de um PostgreSQL acessível. A forma mais fácil de ter esse PostgreSQL sem instalar nada extra é subir só o banco pelo Docker Compose......

docker compose up postgres

E então, em outro terminal, rodar a aplicação normalmente:

dotnet restore CashFlow.sln
dotnet build CashFlow.sln
dotnet run --project src/CashFlow.Api

daí por padrão a aplicação sobe em:

- API: `http://localhost:5080`
- Swagger: `http://localhost:5080/swagger`
- Health check: `http://localhost:5080/health`

--- Como testar a API

Existem três jeitos de testar, do mais simples ao mais completo. eu vou indicar começar pelo Swagger — é o caminho mais rápido para "ver a aplicação funcionando" sem precisar instalar nada além do que já foi pedido para rodar o projeto.

=======> 1. Pelo Swagger, direto no navegador (o jeito mais fácil)**

Um roteiro rápido de teste manual, direto pelo Swagger:

1. Abra POST /api/v1/launches e registre um crédito, por exemplo com amount: 500 e type: Credit.
2. Registre também um débito, com amount: 200 e type: Debit, na mesma data.
3. Daí abre GET /api/v1/daily-balances/{date} com a mesma data e confira o saldo — como a consolidação roda em background, pode levar um instante até o saldo aparecer como Consolidated
4. Depois tente registrar um lançamento com valor negativo ou zero — a API deve responder 400 Bad Request com a mensagem de validação, em vez de aceitar o dado inválido.


=======> 2. Pelos testes automatizados

Os testes automatizados já cobrem esses mesmos fluxos de ponta a ponta, então rodá-los é uma forma rápida de confirmar que tudo está funcionando como esperado, sem depender de testar manualmente endpoint por endpoint:

Como eu vou acessar a documentação Swagger???

A API  via Swagger. 

http://localhost:8080/swagger

EU optei por organizar o projeto em camadas, seguindo os princípios da Clean Architecture, com conceitos de DDD (entidades, objetos de valor, eventos de domínio) na camada de domínio, e CQRS através do MediatR na camada de aplicação.

=======O que acontece, quando você registra um lancamento

Eu achei mais didático contar essa parte como uma história:

1. A requisição POST /api/v1/launches chega ao LaunchesController. A controller não tem regra de negócio nenhuma
2. Antes do comando chegar no handler que faz o trabalho, ele passa por dois "behaviors" configurados no pipeline: um valida os dados (ValidationBehavior, usando as regras do FluentValidation) e outro registra logs. Se a validação falhar, o fluxo nem chega a ser chamado.
3. O RegisterLaunchCommandHandler cria o lançamento através do método Launch.Create. É esse método — e não o handler — que garante que um lançamento nunca existe em estado inválido (valor negativo, tipo desconhecido, etc.). O lançamento é então salvo no banco de dados de forma síncrona, e essa transação é confirmada....commit
4. daí só depois de o lançamento já estar salvo com segurança no banco, o handler tenta avisar que aquela data precisa ser consolidada, colocando um sinal em uma fila interna..
5. Em paralelo, um worker fica consumindo essa fila e recalculando o saldo da data sinalizada...


Os padrões de projeto que usei...


- Clean Architecture => Divisão em Domain...Application..Infrastructure...e Api
 Para a regra de negócio não depender de detalhes técnicos, e para poder trocar banco, framework ou até criar novos módulos sem tocar em código já validado |

- CQRS => Commands e Queries, na camada Application eu separarei claramente o que muda dado de o que só lê dado.

-  Repository => ILaunchRepository, IDailyBalanceRepository 

- Injeção de Dependência => Inversão de Dependência... para as camadas de dentro dependerem só de interfaces, e nunca de uma implementação concreta específica...


======= Como o banco de dados foi modelado

O banco é PostgreSQL, não existe nenhum script SQL manual para rodar. A própria aplicação aplica as migrations automaticamente na inicialização, então subir o projeto (por Docker ou localmente) já deixa o banco pronto para uso.

Tem somente duas tabelas:
┌───────────────────────────────────┐        ┌────────────────────────────────────────┐
│              launches             │        │            daily_balances              │
├───────────────────────────────────┤        ├────────────────────────────────────────┤
│ Id                uuid       (PK) │        │ Id                  uuid          (PK) │
│ Description       varchar(200)    │        │ ReferenceDate       date       (UQ)*   │
│ amount             numeric(18,2)  │        │ total_credits       numeric(18,2)      │
│ Type               varchar(20)    │        │ total_debits        numeric(18,2)      │
│ launch_date        date      (IX) │◄──┐    │ closing_balance     numeric(18,2)      │
│ created_at_utc     timestamptz    │   │    │ Status              varchar(20)        │
└───────────────────────────────────┘   │    │ ConsolidatedAtUtc   timestamptz (null) │
                                        │    │ FailedAttempts      integer            │
                    agregados por data  └────┤ FailureReason       varchar(1000) null │
                    (sem FK física —         │ RowVersion          bytea (concorrência)│
                    relação é lógica,         └────────────────────────────────────────┘
                    calculada em runtime)

  (PK) = chave primária   
  (UQ) = índice único   
  (IX) = índice não único
  * ux_daily_balances_reference_date garante uma única linha por data


======= Como os testes automatizados foram organizados

Separei os testes em 3 parte para rodar;

--->  Suíte de unidade
dotnet test tests/CashFlow.UnitTests/CashFlow.UnitTests.csproj

--->  Suíte de integração (exige Docker em execução)
dotnet test tests/CashFlow.IntegrationTests/CashFlow.IntegrationTests.csproj

---> As duas de uma vez
dotnet test CashFlow.sln

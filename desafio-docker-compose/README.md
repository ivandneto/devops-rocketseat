# Fada do Dente — API com Docker Compose

## O que é
API fada do dente, foi montada para registrar a queda de cada dente de uma criança, como um ponto marcante na vida dela.
Dessa forma podemos deixar registrado o momento especial daquele dentinho!

A API desenvolvida em Python + FastAPI sendo utilizado o banco PostgreSQL em conjunto, para registro das ações.

Com a necessidade de subir vários serviços em conjunto, foi realizado o projeto inteiramente em Docker e Docker Compose a fim de facilitar o processo.

## Como rodar
obs.: Todos os comandos devem ser executados na pasta desafio-docker-compose.

1. Crie o `.env` a partir do modelo e troque os valores `troque-aqui`:

   ```bash
   cp .env.example .env
   ```

2. Inicie o serviço todo com o comando:  
   
   ```bash
   docker compose up -d --build
   ```

3. Para validar se está tudo correto, rode o:

   ```bash
   docker compose ps
   ```
   verifique na coluna **STATUS**, o `banco` deve aparecer como `Up (healthy)` e a `api` como `Up`.

4. Abra o Swagger em http://localhost:8002/docs
   (se mudou a porta no `docker-compose.yml`, troque o `8002`)

## Testando a conexão API ↔ banco
1. **Cadastre uma pessoa pela API**
   - No Swagger, abra `POST /pessoas` e clique em **Try it out**.
   - Troque `"string"` pelo nome da pessoa e clique em **Execute**.
   - A resposta deve ser **201** (criado).

2. **Confira pela API**
   - Abra `GET /pessoas`, clique em **Try it out** e depois em **Execute**.
   - A pessoa cadastrada deve aparecer na lista.

3. **Confira direto no banco** (a prova de que o dado está no PostgreSQL)
   - Entre no banco com o usuário da aplicação:
     ```bash
     docker compose exec banco psql -U <valor de FADA_APP_USER no seu .env> -d <valor de DB_NAME no seu .env>
     ```
   - Dentro do psql, consulte a tabela:
     ```sql
     SELECT * FROM pessoas;
     ```
   - A pessoa deve aparecer. Para sair, digite `\q`.

## Decisões
- Utilizado multistage foi utilizado primeiro para instalação das bibliotecas e posteriormente apenas utilizar o resultado gerado, O ganho é a imagem final menor e mais limpa.
- Utilizado Alpine para que o mesmo traga a leveza necessária na aplicação, deixando mais compacta.
- Usuário do banco: a API usa o `appfada2026`, com permissões (SELECT, INSERT, UPDATE, DELETE), em vez do root.
- Usuário do container: a API roda como `appuser`, não como root.
- A necessidade do Healthcheck foi para que a API apenas subisse assim que tudo estivesse criado pelo banco de dados.
- Porta 8002 fora do padrão foi utilizada por já existir outras aplicações em funcionamento em minha máquina, no qual gerou conflito durante a atividade.
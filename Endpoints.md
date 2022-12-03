 A API que criamos utilizando como url base `https://termostato.programame.dev`, possui os seguintes endpoints para consumo e produção de dados:

# Requisições

 A API utiliza os seguintes endpoints para obter ou criar registros no banco de dados, sendo eles protegidos pela autorização por token JWT

## Autenticação

 Os endpoints atuam sobre a autenticação de usuários na API da seguinte forma:

- `POST /api/auth`: Autentica o usuário à partir do código de arduino fornecido e retorna um token JWT:
  - Body:
    ```json
    {
      "arduinoCode": 123456
    }
    ```

## Arduínos

 Os endpoints que atuam sobre a criação e listagem de placas (sensores) no banco de dados, são estruturados da seguinte maneira:

- `GET /api/arduino`: Lista todas as placas arduino salvas no banco de dados.
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
- `POST /api/arduino`: Cria uma nova placa arduino no banco de dados. Corpo da requisição:
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
  - Body:
    ```json
    {
      "code":123456,
      "name": "Impressora"
    }
    ```

- `PUT /api/arduino/<código arduino>`: Atualiza uma placa arduino a partir do código passado. Corpo da requisição:
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
  - Body:
    ```json
    {
      "code":123456,
      "name": "Impressora"
    }
    ```

- `DELETE /api/arduino/<código arduino>`: Deleta o arduino a partir do código passado. Corpo da requisição:
  - Headers:
    ```
    Authorization: <Token JWT>
    ```

## Conexões

Os endpoints que atuam sobre a criação e listagem de conexões entre os sensores (Arduinos) e os dispositivos mobile são:

- `GET /api/connections/<Android Id>`: Lista todos os arduinos conectados ao dispositivo mobile.

- `GET /api/connections/check/<Android ID>`: Verifica se o dispositivo mobile possui alguma conexão já criada.

- `POST /api/connections`: Cria uma nova conexão entre o dispositivo mobile e o arduinos passados. Corpo da requisição:
  - Body:
    ```
    {
      "androidId": <Android ID do mobile>,
      "arduinoCode": 123456
    }
    ```

- `DELETE /api/connections`: Deleta uma conexão entre o dispositivo mobile e o arduino passado. Corpo da requisição:
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
  - Body:
    ```
    {
      "androidId": <Android ID do mobile>,
      "arduinoCode": 123456
    }
    ```

## Registros de temperatura e umidade

 Os endpoints que atuam sobre a criação e listagem de registros de temperatura e umidade no banco de dados possuem essa estrutura:

- `GET /api/record`: Lista todos os registros de temperatura e umidade para os códigos de placas passados.
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
  - Query:
    ```
    arduinos: <Id da placa>
    ```
- `GET /api/record/recent`: Lista os registros de temperatura criados nos últimos minutos passados como parâmetro (padrão 5) e umidade para os códigos de placas passados.
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
   - Query:
     ```
     arduinos: <Id da placa>
     minutes: <Minutos desde que o registro foi salvo | padrão 5>
     ```
- `GET /api/record/last`:Retorna o último registro de temperatura e umidade para os códigos de placas passados.
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
   - Query:
     ```
     arduinos: <Id da placa>
     ```
- `POST /api/record`: Salva um novo registro de temperatura e umidade no banco de dados. Corpo da requisição:
  - Headers:
    ```
    Authorization: <Token JWT>
    ```
  - Body:
    ```json
    {
      "temperature": 25.71,
      "humidity": 76.45,
      "arduinoCode": 123456
    }
    ```

# Respostas

 A API retorna respostas JSON, seguindo um formato padrão em todos os seus endpoints, com resultados válidos sendo representados como `Array<object>` e resultados errados ou vazios sendo retornados como `null`, seguindo o modelo de resposta:
```json
{
  "result": Array|null
  "message": "",
}
```
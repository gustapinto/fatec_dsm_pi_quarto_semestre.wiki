A API possui os seguintes endpoints para consumo e produção de dados, usando como url base `https://termostato.programame.dev`:

# Requisições

## Autenticação

Os enpoints que atuam sobre a autenticação de usuários na API:
- `POST /api/auth`: Autentica o usuário a partir do código de arduino passado e retorna um token JWT:
  ```json
  {
    "arduinoCode": 123456
  }
  ```

## Arduínos (Requer autenticação)

Os endpoints que atuam sobre a criação e listagem de placas (sensores) no banco de dados:

- `GET /api/arduino`: Lista todas as placas arduino salvas no banco de dados
- `POST /api/arduino`: Salva uma nova placa arduino no banco de dados. Corpo da requisição:
  ```json
  {
    "code":123456,
    "name": "Impressora"
  }
  ```

## Registros de temperatura e umidade (Requer autenticação)

Os endpoints que atuam sobre a criação e listagem de registros de temperatura e umidade no banco de dados:

- `GET /api/record?arduinos=123456`: Lista todos os registros de temperatura e umidade para os códigos de placas passados
- `GET /api/record/recent?arduinos=123456&minutes=15`: Lista os registros de temperatura criados nos últimos minutos passados como parâmetro (padrão 5) e umidade para os códigos de placas passados
- `POST /api/record`: Salva um novo registro de temperatura e umidade no banco de dados. Corpo da requisição:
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
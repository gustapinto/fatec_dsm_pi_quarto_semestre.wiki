A API possui os seguintes endpoints para consumo e produção de dados, usando como url base `https://termostato.programame.dev`:

# Requisições

## Arduínos

Os endpoints que atuam sobre a criação e listagem de placas (sensores) no banco de dados:

- `GET /api/arduino`: Lista todas as placas arduino salvas no banco de dados
- `POST /api/arduino`: Salva uma nova placa arduino no banco de dados. Corpo da requisição:
  ```json
  {
    "code": <Código da placa>,
    "name": "<Nome da placa>"
  }
  ```

## Registros de temperatura e umidade

Os endpoints que atuam sobre a criação e listagem de registros de temperatura e umidade no banco de dados:

- `GET /api/record?arduinos=<Código da placa>`: Lista todos os registros de temperatura e umidade para os códigos de placas passados
- `GET /api/record/recent?arduinos=<Código da placa>&minutes=<Minutos | opcional>`: Lista os registros de temperatura criados nos últimos minutos passados como parâmetro (padrão 5) e umidade para os códigos de placas passados
- `POST /api/record`: Salva um novo registro de temperatura e umidade no banco de dados. Corpo da requisição:
  ```json
  {
    "temperature": <Temperatura>,
    "humidity": <Umidade>,
    "arduinoCode": <Código da placa>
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
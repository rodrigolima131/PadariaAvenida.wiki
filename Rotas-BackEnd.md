#Motivação

Abaixo seguem as rotas, como devem ser chamadas, e o retorno esperado.

As rotas com método `POST`, devem ser enviadas com um `JSON` no BODY. O [axios](https://www.npmjs.com/package/axios) já seta o `content-type` da requisição para `aplication/json`, então basta enviar como no [exemplo no stack overflow](https://github.com/axios/axios/issues/1440#issuecomment-379355382) ou como mencionado na [documentação](https://www.npmjs.com/package/axios#axios-api)

As rotas com método get, devem ser apenas chamadas. Em sua maioria, irão retornar um `array de json` ou um `json` apenas.

# Indíce
- [Clientes](#Clientes)


# Clientes
## Adicionar novo cliente
- Tipo: `POST`
- Endpoint: `/cliente/add`
- Json: `NOME (STRING)`, `CPF (STRING)`, `TELEFONE (STRING)`
```
{
    "nome": "Nome do Cliente",
    "cpf": "000.000.000-00",
    "telefone": "(11) 4444-4444"
}
```
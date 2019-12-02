# IMPORTANTE

Abaixo seguem as rotas, como devem ser chamadas, e o retorno esperado.

As rotas com método `POST`, devem ser enviadas com um `JSON` no BODY. O [axios](https://www.npmjs.com/package/axios) já seta o `content-type` da requisição para `aplication/json`, então basta enviar como no [exemplo no stack overflow](https://github.com/axios/axios/issues/1440#issuecomment-379355382) ou como mencionado na [documentação](https://www.npmjs.com/package/axios#axios-api)

As rotas com método get, devem ser apenas chamadas. Em sua maioria, irão retornar um `array de json` ou um `json` apenas.

# Indíce
- [Clientes](#Clientes)
- [Comandas](#Comandas)
- [Produtos](#Produtos)
- [Pedidos Comandas](#pedidos-comandas)
- [Estoque](#Estoque)


# Clientes
## Adicionar novo cliente
- Tipo: `POST`
- Endpoint: `/cliente/add`
- Json: `NOME (STRING)`, `CPF (STRING)`, `TELEFONE (STRING) (OPCIONAL)`
```
{
    "nome": "Nome do Cliente",
    "cpf": "000.000.000-00",
    "telefone": "(11) 4444-4444"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

`cpf` é chave única. Caso tentar adicionar um mesmo `cpf` 2 vezes, será retornado `status 404` com json:
```
{
    "error":404, 
    "message":"Cliente já adicionado."
}
```


## Recuperar todos clientes da base
- Tipo: `GET`
- Endpoint: `/cliente/all`
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "nome": "João Foo Bar",
        "telefone": "(11) 4444-0000"
    },
    {
        "ID": 2,
        "nome": "Ana Foo Bar",
        "telefone": "(11) 4444-0013"
    },
    {
        "ID": 3,
        "nome": "Sidnei Foo Bar",
        "telefone": "(11) 4444-0025"
    },
    {
        "ID": 4,
        "nome": "Abdu Sala",
        "telefone": "(11) 4444-0011"
    }
]
```

## Procurar um único cliente (Normalmente pelo CPF)
- Tipo: `POST`
- Endpoint: `/cliente/find`
- Json: `where (STRING)`
```
{
    "where": "cpf = '123.456.789-00'"
}
```
ou
```
{
    "where": "nome = 'João Foo Bar'"
}
```
- Exemplo retorno:
```
{
    "ID": 1,
    "cpf": "123.456.789-00",
    "nome": "João Foo Bar",
    "telefone": "(11) 4444-0000"
}
```


## Deletar um cliente
- Tipo: `POST`
- Endpoint: `/cliente/del`
- Json: `ID (INTEIRO)`
```
{
    "ID": 1
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Editar Cliente

- Tipo: `POST`
- Endpoint: `/cliente/edit`
- Json: `set (String)`, where (String)
```
{
    "set": "nome = 'João Foo Bar Editado'",
    "where": "ID = 1"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

# Comandas
## Procurar comandas ativas
- Tipo: `GET`
- Endpoint: `/comandas/active`
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "cliente_id": 1,
        "data_comanda": "2019-11-05",
        "fim": null,
        "inicio": "2019-11-05 22:12:17.346862",
        "nome": "João Foo Bar",
        "total": 21.7
    },
    {
        "ID": 2,
        "cliente_id": 2,
        "data_comanda": "2019-11-06",
        "fim": null,
        "inicio": "2019-11-06 03:02:32.700542",
        "nome": "Ana Foo Bar",
        "total": 0
    }
]
```

## Procurar comanda ativa pelo cliente_id

- Tipo: `POST`
- Endpoint: `/comandas/find_by_user_id`
- Json: `cliente_id (Inteiro)`
```
{
    "cliente_id": 2
}
```
- Retorno exista comanda ativa:
```
{
    "ID": 2,
    "cliente_id": 2,
    "data_comanda": "2019-11-06",
    "fim": null,
    "inicio": "2019-11-06 03:02:32.700542"
}
```
- retorno caso este cliente não tenha comanda ativa:
```
{}
```

## Procurar comandas finalizadas
- Tipo: `GET`
- Endpoint: `/comandas/finished`
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "cliente_id": 1,
        "data_comanda": "2019-11-05",
        "fim": "2019-11-06 03:05:41.971060",
        "inicio": "2019-11-05 22:12:17.346862",
        "nome": "João Foo Bar",
        "total": 21.7
    }
]
```

## Iniciar nova comanda

- Tipo: `POST`
- Endpoint: `/comandas/start`
- Json: `cliente_id (Inteiro)`
```
{
    "cliente_id": 2
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Finalizar comanda

- Tipo: `POST`
- Endpoint: `/comandas/finish`
- Json: `cliente_id (Inteiro)`
```
{
    "cliente_id": 2
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Pegar valor total comanda por ID da comanda

- Tipo: `POST`
- Endpoint: `/comandas/total`
- Json: `comanda_id (Inteiro)`
```
{
    "comanda_id": 2
}
```
- Retorno: `{"total": 100.00}`

## Deletar comanda

- Tipo: `POST`
- Endpoint: `/comandas/delete`
- Json: `cliente_id (Inteiro), data (STRING) [FORMATO UTC -> yyyy-MM-dd]`

OBS.: a `data` é **OPCIONAL**. Caso não for passado nada, o valor default será o dia atual.
```
{
    "cliente_id": 2,
    "data": "2019-11-05"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Editar comanda 

**DEPRECIADA**, pois acredito não ser necessário usar em produção [outras rotas manipulam melhor o banco], usar apenas para testes

- Tipo: `POST`
- Endpoint: `/comandas/edit`
- Json: `set (String)`, where (String)
```
{
    "set": "fim =  '2019-11-06 03:05:41.971060'",
    "where": "ID = 1"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

# Produtos
## Adicionar Produto

Adiciona um novo produto no banco de dados. Ao adicionar um produto, automaticamente este será incluso ao estoque, com quantidade 0.

- Tipo: `POST`
- Endpoint: `/produto/add`
- Json: `produto (String), valor (Double), unidade(STRING)`

Exemplo 1:
```
{
    "produto": "Pão de queijo",
    "valor": 10.30,
    "unidade": "unidade"
}
```

Exemplo 2:
```
{
    "produto": "Saco de farinha 5 kg",
    "valor": 30.55,
    "unidade": "saco"
}
```

Exemplo 3:
```
{
    "produto": "Bala Fini",
    "valor": 5.50,
    "unidade": "pacote"
}
```

Exemplo 4:
```
{
    "produto": "Pão Francês",
    "valor": 14.30,
    "unidade": "Kg"
}
```

- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`


## Procurar todos produtos da base

- Tipo: `GET`
- Endpoint: `/produtos/all`
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "produto": "Coca-Cola 2l",
        "unidade": "Unidade",
        "valor": 10.5
    },
    {
        "ID": 2,
        "produto": "Pão Francês",
        "unidade": "Kg",
        "valor": 9.4
    },
    {
        "ID": 3,
        "produto": "Pão de queijo",
        "unidade": "unidade",
        "valor": 10.3
    },
    {
        "ID": 4,
        "produto": "Bala Fini",
        "unidade": "pacote",
        "valor": 5.5
    }
]
```

## Procurar produto por uma substring

Pode ser usado na busca para adicionar a comanda

- Tipo: `POST`
- Endpoint: `/produto/like`
- Json: `produto (String)`

```
{
    "produto": "bala"
}
```

- Retorno :
```
[
    {
        "ID": 4,
        "produto": "Bala Fini",
        "unidade": "pacote",
        "valor": 5.5
    },
    {
        "ID": 5,
        "produto": "Bala Yougurte",
        "unidade": "unidade",
        "valor": 0.2
    }
]
```

- Retorno sem produtos similares a busca:
```
[]
```

## Deletar produto

- Tipo: `POST`
- Endpoint: `/produto/del`
- Json: `produto_id (Integer)`
```
{
    "produto_id": 3
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Editar produto

- Tipo: `POST`
- Endpoint: `/produto/edit`
- Json: `query (String), where(String)`
```
{
    "query": "produto = 'Bala Fini Pacote'",
    "where": "ID = 4"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`


# Pedidos Comandas
## Procurar pedidos inseridos em uma comanda
- Tipo: `POST`
- Endpoint: `/pedido/produtos_comanda`
- Json: `comanda_id (Integer)`
```
{
    "comanda_id": 27
}
```
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "comanda_id": 27,
        "produto": "Coca-Cola 2l",
        "produto_id": 1,
        "quantidade": 1.0,
        "unidade": "Unidade",
        "valor": 10.5
    },
    {
        "ID": 2,
        "comanda_id": 27,
        "produto": "Pão Francês",
        "produto_id": 2,
        "quantidade": 3.0,
        "unidade": "Kg",
        "valor": 9.4
    }
]
```


## Inserir produtos na comanda

- Tipo: `POST`
- Endpoint: `/pedido/add_produto`
- Json: `comanda_id (Integer), produto_id(Integer), quantidade(Integer)`
```
{
    "comanda_id": 56,
    "produto_id": 6,
    "quantidade": 1
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Remover produtos da comanda

- Tipo: `POST`
- Endpoint: `/pedido/remove_produto`
- Json: `comanda_id (Integer), produto_id(Integer)`
```
{
    "comanda_id": 56,
    "produto_id": 6
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Editar pedidos na comanda

- Tipo: `POST`
- Endpoint: `/pedido/edit_pedido`
- Json: `query (string), where(String)`
```
{
    "query": "quantidade = 5",
    "where": "comanda_id = 56 and produto_id = 6"
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`


# Estoque
## Adicionar Produto ao estoque

Sempre que for adicionado um produto pelo endpoint `/produto/add`, será automaticamente incluso ao estoque com quantidade = 0.

## Editar Estoque

- Tipo: `POST`
- Endpoint: `/estoque/edit`
- Json: `produto_id (Integer), quantidade(Integer)`
```
{
    "produto_id": 2,
    "quantidade": 300
}
```
- Retorno: Se a operação tiver sucesso, o retorno sera `Status 200`, com um json padrão `{"ok": true}`

## Procurar todos produtos no estoque

- Tipo: `GET`
- Endpoint: `/estoque/all`
- Exemplo de retorno:
```
[
    {
        "ID": 1,
        "produto": "Coca-Cola 2l",
        "produto_id": 1,
        "quantidade": 300
    },
    {
        "ID": 2,
        "produto": "Pão Francês",
        "produto_id": 2,
        "quantidade": 301
    },
    {
        "ID": 3,
        "produto": "Pão de queijo",
        "produto_id": 3,
        "quantidade": 0
    },
    {
        "ID": 4,
        "produto": "Bala Fini Pacote",
        "produto_id": 4,
        "quantidade": 0
    },
    {
        "ID": 5,
        "produto": "Bala Yougurte",
        "produto_id": 5,
        "quantidade": 0
    }
]
```

## Visualizar um único produto no estoque

- Tipo: `POST`
- Endpoint: `/estoque/view_product`
- Json: `produto_id (Integer)`
```
{
    "produto_id": 2
}
```
- Retorno: 

```
{
    "produto": "Coca-Cola 2l",
    "produto_id": 1,
    "quantidade": 300
}
```


Este modo de sincronização atende o seguinte fluxo de operação:

1. Pedidos são criados no Agroshow pelos vendedores, ficando com um status de "Rascunho", após passar por uma etapa de aprovação/validação pelos gerentes, estes pedidos vão para o status "Liberado".
1. O seu ERP faz uma requisição para o Agroshow retornar a lista de pedidos "Liberado".
1. O seu ERP persiste a lista de pedido.
1. Quando o seu ERP faz alguma operação de faturamento/devolução/cancelamento sobre estes pedidos notifica o Agroshow desta ação.

## Recuperando a lista de pedidos

### URL

GET http://api.agroshow.biz/api/pedidos?_nq=liberados

### Campos de retorno

- `pedidos` uma lista de objetos Pedido
   - `id` (Integer): ID do pedido no Agroshow
   - `numero` (String: 20): Número do pedido, pode ser do bloco do vendedor ou gerado pelo sistema
   - `cliente`
      - `id` (Integer): ID do cliente no Agroshow
      - `idImportado` (String: 15): ID da entidade [[Clientes]] de seu ERP
   - `dataPedido` (Date): no formato dd/MM/yyyy
   - `dataEntrega` (Date): no formato dd/MM/yyyy
   - `observacao` (String: 1000)
   - `enderecoEntrega`
      - `tipo` (String: 15): um entre ENTREGA, COBRANCA, FATURAMENTO, RESIDENCIAL, COMERCIAL
      - `codigoPostal` (String: 10): CEP
      - `numero` (String: 10)
      - `logradouro` (String: 30)
      - `complemento` (String: 30)
      - `bairro` (String: 30)
      - `cidade`
        - `nome` (String: 30)
        - `ibge` (String: 15)
        - `uf`
           - `nome` (String: 30)
           - `sigla` (String: 10)
           - `pais` 
             - `nome` (String: 30)
             - `sigla` (String: 10)
   - `enderecoFaturamento`
      - `tipo` (String: 15): um entre ENTREGA, COBRANCA, FATURAMENTO, RESIDENCIAL, COMERCIAL
      - `codigoPostal` (String: 10): CEP
      - `numero` (String: 10)
      - `logradouro` (String: 30)
      - `complemento` (String: 30)
      - `bairro` (String: 30)
      - `cidade`
        - `nome` (String: 30)
        - `ibge` (String: 15)
        - `uf`
           - `nome` (String: 30)
           - `sigla` (String: 10)
           - `pais` 
             - `nome` (String: 30)
             - `sigla` (String: 10)
  - `dataPrimeiroVencimento` (Date): no formato dd/MM/yyyy
  - `dataUltimoVencimento` (Date): no formato dd/MM/yyyy
  - `tipoFrete` (String: 10): um entre FIB, FOB
  - `valorFrete` (Double)
  - `valorTotal` (Double)
  - `tipo` (String: 15): um entre VENDA, REMANEJAMENTO, BONIFICACAO, RESERVA, DEVOLUCAO
  - `itens` uma lista de objetos Item
     - `id` (Integer): ID do item pedido no Agroshow
     - `produto`
        - `id` (Integer): ID da entidade [[Produtos]] no Agroshow
        - `idImportado` (String: 15): ID da entidade [[Produtos]] do seu ERP
     - `quantidadePedido` (Double): Quantidade em unidade do produto.
     - `percentualDesconto` (Double)
     - `valorTabela` (Double): valor do produto na lista de preço
     - `valorUnitario` (Double): valor unitário da venda
     - `valorTotal` (Double)
 - `vendedor`
    - `id` (Integer) ID da entidade [[Vendedores]] no Agroshow
    - `idImportado` (String: 15) ID da entidade [[Vendedores]] no seu ERP
 - `transportadora`
    - `id` (Integer) ID da entidade [[Transportadoras]] no Agroshow
    - `idImportado` (String: 15) ID da entidade [[Transportadoras]] no seu ERP
 - `quantidadeParcelas` (Integer)
 - `parcelas` uma lista de objetos Parcela
    - `id` (Intger) ID da parcela no Agroshow
    - `numero` (Integer)
    - `dataVencimento` (Date): no formato dd/MM/yyyy
    - `valor` (Double)
    - `observacao` (String: 1000)
 - `status` (String: 15): um entre PENDENTE,A_REVISAR, AGUARDANDO_LIBERACAO, BLOQUEADO, FATURADO_PARCIAL, A_FATURAR, AGUARDAR_FATURAMENTO, FATURADO      
     
### Exemplo

GET http://api.agroshow.biz/api/pedidos?_nq=liberados

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8

### Retorno

```json
{
   "pedidos":[
      {
         "id":2,
         "numero":"A3",
         "cliente":{
            "id":1,
            "idImportado":""
         },
         "dataPedido":"29/03/2016",
         "dataEntrega":"29/03/2016",
         "observacao":"",
         "enderecoEntrega":{
            "id":9,
            "codigoPostal":"59632056",
            "numero":"333",
            "logradouro":"IBIPORA",
            "complemento":"SALA 602",
            "bairro":"CENTRO",
            "cidade":{
               "id":17127,
               "nome":"Pato Branco",
               "cep":"",
               "ibge":null,
               "uf":{
                  "sigla":"PR",
                  "nome":"Paraná",
                  "pais":{
                     "nome":"Brasil",
                     "sigla":"BR"
                  }
               }
            },
            "tipo":"ENTREGA"
         },
         "enderecoFaturamento":{
            "codigoPostal":"59632056",
            "numero":"333",
            "logradouro":"IBIPORA",
            "complemento":"SALA 602",
            "bairro":"CENTRO",
            "cidade":{
               "nome":"Pato Branco",
               "ibge":"",
               "uf":{
                  "sigla":"PR",
                  "nome":"Paraná",
                  "pais":{
                     "nome":"Brasil",
                     "sigla":"BR"
                  }
               }
            },
            "tipo":"FATURAMENTO"
         },
         "dataPrimeiroVencimento":"29/04/2016",
         "dataUltimoVencimento":"29/03/2016",
         "quantidadeParcelas":1,
         "transportadora":{
            "id": 1,
            "idImportado":"123"
         },
         "tipoFrete":"FOB",
         "valorFrete":0.0,
         "valorTotal":240.0,
         "valorDesconto":0.0,
         "tipo":"VENDA",
         "itens":[
            {
               "id":2,
               "produto":{
                  "id":1,
                  "idImportado":"1"
               },
               "quantidadePedido":2.0,
               "percentualDesconto":0,
               "valorTabela":120.0,
               "valorUnitario":120.0,
               "valorTotal":240.0
            }
         ],
         "status":"A_FATURAR",
         "vendedor":{
            "id": 1,
            "idImportado":"123"
         },
         "parcelas":[
            {
               "id":2,
               "numero":1,
               "dataVencimento":"29/04/2016",
               "valor":240.0,
               "observacao":""
            }
         ]
      }
   ]
}

```

## Notificando um faturamento

### URL

- POST http://api.agroshow.biz/api/pedidos/ < ID_PEDIDO > /itens/ < ID_ITEM_PEDIDO > /movimentacoes

Onde:
- `ID_PEDIDO` é o ID do pedido no Agroshow
- `ID_ITEM_PEDIDO` é o ID do item pedido no AGroshow
 

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `dataEmissao` (Date): no fomato dd/MM/yyyy, data faturamento ou emissão da Nota fiscal
- `quantidade` (Double): Quantidade do item pedido que foi faturado
- `nf` (String: 10): Número da nota fiscal
- `serie` (String: 3): série da nota fiscal
- `operacao` (String: 15): Neste caso o valor sempre é FATURAMENTO.

### Exemplo
Faturando o item pedido de ID 123 do pedido 987:

POST http://api.agroshow.biz/api/pedidos/987/itens/123/movimentacoes

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8

```json
{
   "movimentacao":{
      "dataEmissao":"31/03/2016",
      "quantidade":2,
      "nf":"4545445",
      "serie":"1",
      "operacao":"FATURAMENTO"
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST

## Noticando uma devolução

*É o mesmo precesso da notificação de faturamento, apenas o campo 'operação' assume o valor 'DEVOLUCAO'*
### URL

- POST http://api.agroshow.biz/api/pedidos/ < ID_PEDIDO > /itens/ < ID_ITEM_PEDIDO > /movimentacoes

Onde:
- `ID_PEDIDO` é o ID do pedido no Agroshow
- `ID_ITEM_PEDIDO` é o ID do item pedido no AGroshow
 

### Parâmetros

Envie um JSON no corpo da requisição, contendo:

- `dataEmissao` (Date): no fomato dd/MM/yyyy, data faturamento ou emissão da Nota fiscal
- `quantidade` (Double): Quantidade do item pedido que foi faturado
- `nf` (String: 10): Número da nota fiscal
- `serie` (String: 3): série da nota fiscal
- `operacao` (String: 15): Neste caso o valor sempre é DEVOLUCAO.

### Exemplo
Realizando a devolução do item pedido de ID 123 do pedido 987:

POST http://api.agroshow.biz/api/pedidos/987/itens/123/movimentacoes

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8

```json
{
   "movimentacao":{
      "dataEmissao":"31/03/2016",
      "quantidade":2,
      "nf":"4545445",
      "serie":"1",
      "operacao":"DEVOLUCAO"
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST



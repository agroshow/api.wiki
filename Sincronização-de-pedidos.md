
Este modo de sincronização atende o seguinte fluxo de operação:

1. Pedidos são criados no Agroshow pelos vendedores, ficando com um status de "Rascunho", após passar por uma etapa de aprovação/validação pelos gerentes, estes pedidos vão para o status "Liberado".
1. O seu ERP faz uma requisição para o Agroshow retornar a lista de pedidos "Liberado".
1. O seu ERP persiste a lista de pedido.
1. Quando o seu ERP faz alguma operação de faturamento/devolução/cancelamento sobre estes pedidos notifica o Agroshow desta ação.

## Recuperando a lista de pedidos

### URL

GET http://api.agroshow.biz/api/pedidos?_nq=liberados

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
            "tipo":"ENTREGA"
         },
         "dataPrimeiroVencimento":"29/04/2016",
         "dataUltimoVencimento":"29/03/2016",
         "quantidadeParcelas":1,
         "transportadora":{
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
               "quantidadeFaturada":0,
               "quantidadeDevolvida":0.0,
               "quantidadePedido":2.0,
               "percentualDesconto":0,
               "valorUnitario":120.0,
               "valorTotal":240.0
            }
         ],
         "status":"A_FATURAR",
         "vendedor":{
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

## Noticando uma devolução



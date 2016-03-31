### URL

- POST http://api.agroshow.biz/api/produtos/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para a Produto Semente.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `nome` (String: 30) (__obrigatório__)
- `isGenerico` (Boolean) (__obrigatório__): Neste caso __sempre__ deve ser __true__
- `variedade`
   - `idImportado` (String: 15) (__obrigatório__): ID referente a entidade [[Variedades]]
- `geracao`
   - `idImportado` (String: 15) (__obrigatório__): ID referente a entidade [[Geração]]

### Exemplo

POST http://api.agroshow.biz/api/produtos/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "produto":{
      "idImportado":"123",
      "estado": "ATIVO",
      "nome":"ITEM1",
      "isGenerico":true,
      "variedade":{
         "idImportado":"V123"
      },
      "geracao":{
         "idImportado":"G123"
      }
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
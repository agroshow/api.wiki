### URL

- POST http://api.agroshow.biz/api/produtos/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para a unidade.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `nome` (String: 30) (__obrigatório__)
- `isGenerico` (Boolean) (__obrigatório__): Neste caso o valor deve ser sempre __false__ 
- `generico`
   - `idImportado` (String: 15): ID referente a entidade [[Produtos Semente]]
- `embalagem`
   - `idImportado` (String: 15): ID referente a entidade [[Embalagens]]
- `tratamento`
   - `idImportado` (String: 15): ID referente a entidade [[Tratamentos]]

### Exemplo

POST http://api.agroshow.biz/api/produtos/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "produto":{
      "idImportado":"123",
      "estado":"ATIVO",
      "nome":"PRODUTO1",
      "isGenerico":false,
      "generico":{
         "idImportado":"567"
      },
      "embalagem":{
         "idImportado":"15"
      },
      "tratamento":{
         "idImportado":"456"
      }
   }
}

```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
### URL

- POST http://api.agroshow.biz/api/embalagens/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para embalagem.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `un`: Unidade utilizada na embalagem
    - `idImportado` (String: 15) (__obrigatório__): ID para a entidade unidade
- `quantidade` (Integer) (__obrigatório__)
- `descricao` (String: 30)(__obrigatório__)

### Exemplo

POST http://api.agroshow.biz/api/embalagens/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "embalagem":{
      "idImportado":"2",
      "estado":"ATIVO",
      "un":{
         "idImportado":"KG"
      },
      "quantidade":20,
      "descricao":"20 KG"
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
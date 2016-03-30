### URL

- POST http://api.agroshow.biz/api/variedades/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para a variedade.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `nome` (String: 30) (__obrigatório__)
- `especie`
  - `idImportado` (String: 15) (__obrigatório__): ID referente a entidade [[Espécies]]
- `tecnologia`
  - `idImportado` (String: 15) (__obrigatório__): ID referente a entidade [[Tecnologias]]

### Exemplo

POST http://api.agroshow.biz/api/variedades/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "variedade":{
      "idImportado":"SM001",
      "estado":"ATIVO",
      "nome":"SG6418",
      "especie":{
         "idImportado":"SM"
      },
      "tecnologia":{
         "idImportado":"06"
      }
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
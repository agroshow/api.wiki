### URL

- POST http://api.agroshow.biz/api/especies/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para espécie.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `nome` (String: 30) (__obrigatório__)

### Exemplo

POST http://api.agroshow.biz/api/especies/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "especie":{
      "idImportado":"3",
      "estado":"ATIVO",
      "nome":"SOJA"
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
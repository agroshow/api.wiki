### URL

- POST http://api.agroshow.biz/api/vendedores/importar

### Parâmetros

Envie um JSON no corpo da requisição, contendo:


- `idImportado` (String: 15) (__obrigatório__): Código do seu ERP para a vendedor.
- `estado` (Enum) (__obrigatório__): Aceita um entre ATIVO, INATIVO e BLOQUEADO.
- `pessoa`
   - `nome` (String: 80) (__obrigatório__): Nome ou razão social
   - `nomeFantasia` (String: 80): Sobrenome ou nome fantasia
   - `contato`
      - `email` (String: 30)
      - `foneComercial` (String: 15)
      - `celular` (String: 15)
   - `documentos` Uma lista de objetos Documento
      - `type` (String: 10): deve assumir um entre __cnpj, cpf, rg, ie__
      - `valor` (String: 20): o número do documento
    
       
### Exemplo

POST http://api.agroshow.biz/api/vendedores/importar

Content-Type: application/json; charset=utf-8
 
X-AUTH-TOKEN: b09c6d426f884a1b4a832fd8


```json
{
   "idImportado":"000030",
   "estado":"ATIVO",
   "pessoa":{
      "nome":"PEDRO DA SILVA",
      "nomeFantasia":"PEDRO DA SILVA",
      "contato":{
         "email":"pedro@silva.com",
         "foneComercial":"",
         "celular":" "
      },
      "documentos":[
         {
            "type":"cpf",
            "valor":"97217886783"
         },
         {
            "type":"rg",
            "valor":"8954521"
         }
      ]
   }
}
```

### Retorno

Retorna um status HTTP de acordo com o sucesso ou não da operação,

- __Sucesso__: HTTP Status: 200 - OK
- __Erro__: HTTP Status: 400 - BAD REQUEST
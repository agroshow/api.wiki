<!--
## Como funciona
-->

Cada __entidade__ (Pedidos, Clientes, Produtos, etc) existente no Agroshow é acessível através de uma URL. Para fazer a leitura, cadastro e alteração destas entidades, você deverá executar alguns comandos HTTP nesta URL http://api.agroshow.biz/api (os comandos serão detalhados mais adiante).

Por exemplo, vamos analisar a entidade __Produto__. A URL que identifica os produtos é a seguinte: http://api.agroshow.biz/api/produtos. Chamamos isto de __URL raíz__ da entidade Produtos. Ela representa todos os produtos cadastrados no sistema.

Cada registro individual também possui sua URL. Esta URL é sempre composta da URL raíz da entidade, __seguida pelo ID do registro__. Então, um produto cujo ID no banco de dados seja 123, será representado pela URL http://api.agroshow.biz/api/produtos/123.

### Buscando Registros

Para buscar os registros de uma entidade, deve-se utilizar o comando HTTP GET.

Se você fizer um GET na URL raíz da entidade, será retornada uma lista com os 20 primeiros registros cadastrados. Se você fizer GET na URL específica de 1 registro, será retornado apenas aquele registro individual.

Por exemplo, para buscar os primeiros 50 produtos cadastrados, basta fazer um GET no endereço http://api.agroshow.biz/api/produtos?l=50. Onde l ("L") determina o máximo de registros a ser retornado, se você não especificar é assumido __l=20__. Para buscar o produto 1001, basta fazer GET no endereço http://api.agroshow.biz/api/produtos/1001.


### Criando Novos Registros

Para criar novos registros, deve-se executar um comando HTTP POST na URL raíz da entidade. No corpo da requisição, você deve enviar as informações do registro em formato JSON. Também deverá ser informado o header "Content-Type" = "application/json" na requisição.

Em caso de sucesso, será retornado o StatusCode 200 (OK), e o corpo da resposta virá com os ID's da nova entidade criada.

### Atualizando Registros

Para atualizar um registro já existente, basta executar um comando PUT na URL do registro, enviando no corpo da requisição as informações em formato JSON. (Este comando PUT não é utilizado pelos navegadores web, mas é um comando válido do protocolo HTTP). Também deverá ser informado o header "Content-Type" = "application/json" na requisição.

Em caso de sucesso, será retornado o StatusCode 200 (OK).

### Validação de Dados

Ao executar comandos POST e PUT, a API irá validar os dados enviados, de acordo com a descrição da Entidade. Em caso de erro de validação, será retornado o StatusCode 400, e no corpo da resposta será enviado um objeto JSON descrevendo os erros encontrados. O exemplo abaixo mostra uma situação onde o campo nome da Entidade era obrigatório, mas não foi informado.

	{
		"erros": [
			{
				"mensagem": "Este campo é obrigatório.",
				"campo": "nome"
			}
		]
	}

### Criação e Atualização de cadastros alternativa (Importação)

Este modo permite que você crie e atualize as entidades no Agroshow utilizando os ID's de seu próprio ERP. Assim não há necessidade de criar um controle do tipo: produto de ID 123 no Agroshow é equivalente ao produto 987 de seu ERP.

*Este recurso é útil se você tem um fluxo de informação no sentido ERP -> Agroshow.*

Seguindo o nosso exemplo de produto, deve executar o comando HTTP POST para a url http://api.agroshow.biz/api/produtos/importar e no corpo da requisição um objeto JSON semelhante ao descrito abaixo, onde __idIMportado__ é o ID de seu ERP.

	{
		"produto": {			
				"idImportado": "987",
				"nome": "Meu Produto"
			}
	}

Em caso de sucesso, será retornado o StatusCode 200 (OK).

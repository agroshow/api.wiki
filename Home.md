# Integração Agroshow

<!--
## Visão geral
-->

A integração com o Agroshow é feita através de uma API em protocolo HTTP (modelo REST), e os dados são comunicados em formato JSON. Seu software poderá se comunicar com nossos servidores através de requisições HTTP, de forma muito parecida com um navegador de internet.

O protocolo HTTP é utilizado pelos navegadores para se comunicar com servidores web, através dos métodos GET e POST. Você irá utilizar estes mesmos métodos para fazer leitura, cadastro e atualização de registros em nossa API.

É possível desenvolver a integração em qualquer linguagem de programação. Os únicos componentes que você irá precisar são: uma biblioteca para realizar conexões HTTP, e uma biblioteca para leitura/escrita de dados em formato JSON. A maioria das linguagens possuem bibliotecas prontas para este tipo de operação.


## Conteúdo

- [[Getting Started]]
- [[Como Funciona]]
	- [[Buscando Registros|Como-Funciona#buscando-registros]]
	- [[Criando Novos Registros|Como-Funciona#criando-novos-registros]]
	- [[Atualizando Registros|Como-Funciona#atualizando-registros]]
	- [[Excluindo Registros|Como-Funciona#excluindo-registros]]
	- [[Validação de Dados|Como-Funciona#valida%C3%A7%C3%A3o-de-dados]]
- [[Sincronizando Dados na Prática]]
	- [[Buscando Informações: Exemplo Prático|Sincronizando-Dados-na-Prática#buscando-informa%C3%A7%C3%B5es-exemplo-pr%C3%A1tico]]
	- [[Enviando Informações: Exemplo Prático|Sincronizando-Dados-na-Prática#enviando-informa%C3%A7%C3%B5es-exemplo-pr%C3%A1tico]]
- [[Autenticação e Segurança]]
- [[Entidades do Meus Pedidos]]
	- Clientes: [[GET|GET Clientes]] - [[POST|POST Clientes]] - [[PUT|PUT Clientes]]
	- Produtos: [[GET|GET Produtos]] - [[POST|POST Produtos]] - [[PUT|PUT Produtos]]
	- Tabelas de Preço: [[GET|GET Tabelas de Preço]] - [[POST|POST Tabelas de Preço]] - [[PUT|PUT Tabelas de Preço]]
	- Tabelas de Preço por Cliente: [[POST|POST Tabelas de Preço por Cliente]]
	- Tabelas de Preço por Produto: [[GET|GET Produtos <-> Tabelas de Preço]] - [[POST|POST Produtos <-> Tabelas de Preço]] - [[PUT|PUT Produtos <-> Tabelas de Preço]]
	- Transportadoras: [[GET|GET Transportadoras]] - [[POST|POST Transportadoras]] - [[PUT|PUT Transportadoras]]
	- Usuários (Vendedores): [[GET|GET Usuários]]
	- Condições de Pagamento: [[GET|GET Condições de Pagamento]] - [[POST|POST Condições de Pagamento]] - [[PUT|PUT Condições de Pagamento]]
	- Formas de Pagamento: [[GET|GET Formas de Pagamento]] - [[POST|POST Formas de Pagamento]] - [[PUT|PUT Formas de Pagamento]]
	- Pedidos: [[GET|GET Pedidos]]
	- Campos Extras do Pedido: [[GET|GET Campos Extras]] - [[POST|POST Campos Extras]] - [[PUT|PUT Campos Extras]]
	- Bloquear Clientes por Usuário: [[GET|GET Bloquear Clientes por Usuário]] - [[POST/PUT|POST:PUT Bloquear Clientes por Usuário]]
	- Imagens do Produto: [[POST|POST Imagens do Produto]]
- [[Histórico de Revisões]]



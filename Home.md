# Integração Agroshow

<!--
## Visão geral
-->

A integração com o Agroshow é feita através de uma API em protocolo HTTP (modelo REST), e os dados são comunicados em formato JSON. Seu software poderá se comunicar com nossos servidores através de requisições HTTP, de forma muito parecida com um navegador de internet.

O protocolo HTTP é utilizado pelos navegadores para se comunicar com servidores web, através dos métodos GET e POST. Você irá utilizar estes mesmos métodos para fazer leitura, cadastro e atualização de registros em nossa API.

É possível desenvolver a integração em qualquer linguagem de programação. Os únicos componentes que você irá precisar são: uma biblioteca para realizar conexões HTTP, e uma biblioteca para leitura/escrita de dados em formato JSON. A maioria das linguagens possuem bibliotecas prontas para este tipo de operação.


## Conteúdo

- [[Como Funciona]]
	- [[Buscando Registros|Como-Funciona#buscando-registros]]
	- [[Criando Novos Registros|Como-Funciona#criando-novos-registros]]
	- [[Atualizando Registros|Como-Funciona#atualizando-registros]]
	- [[Excluindo Registros|Como-Funciona#excluindo-registros]]
	- [[Validação de Dados|Como-Funciona#valida%C3%A7%C3%A3o-de-dados]]
	- [[Criação e Atualização de cadastros alternativa (Importação)|Como-Funciona#Criação e Atualização de cadastros alternativa (Importação)]]
- [[Entidades para integração]]
	- [[Unidades]]
	- [[Embalagens]]
	- [[Espécies]]
	- [[Tecnologias]]
	- [[Geração]]
	- [[Variedades]]
	- [[Produtos Semente]]
	- [[Tratamentos]]
	- [[Produtos]]
	- [[Vendedores]]
	- [[Clientes]]
- [[Sincronização de pedidos]]
	- [[Recuperando a lista de pedidos|Sincronização de pedidos#Recuperando a lista de pedidos]]
	- [[Notificando um faturamento|Sincronização de pedidos#Notificando um faturamento]]
	- [[Noticando uma devolução|Sincronização de pedidos#Noticando uma devolução]]

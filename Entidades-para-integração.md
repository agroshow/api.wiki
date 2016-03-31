As entidades são formadas por diversas propriedades, e cada propriedade possui um tipo específico.
A API realiza a validação dos dados com base nestes tipos de dados, e recusa operações que não estejam de acordo.

Os tipos aceitos são:

- String: sequência de caracteres `utf-8`, envoltos em aspas duplas. Caso a quantidade de caracteres seja limitada, também é informado a quantidade máxima aceita. Ex: (String: 30) significa que o campo aceita no máximo 30 caracteres.
- Boolean: true ou false.
- Integer: número inteiro.
- Double: número com casas decimais, utiliza o "." (ponto) como separador decimal.
- Date: data no formato dd/MM/yyyy

Todas as entidades possuem um campo chamado "status" do tipo String que aceita apenas três valores, "ATIVO", "INATIVO" e "BLOQUEADO".

## Lista de Entidades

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
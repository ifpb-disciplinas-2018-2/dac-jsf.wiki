# Aula prática

Desenvolva uma aplicação que realize as operações de CRUD para a entidade `Integrante` e `Banda`. 
A funcionalidade precisa estar disponível com UI (interface para o usuário) com um template usável.
As demais informações podem ser inseridas via `script sql`.

```java
class Integrante{
    private int id;
    private String nome;
    private LocalDate dataDeNascimento;
    private CPF cpf = new CPF("");
}
class Banda{
    private int id;
    private String localDeOrigem;
    private String nomeFantasia;
    private List<Integrante> integrantes;
}
```

## Recuperando do banco

O `script` para criação do banco.

```
CREATE TABLE integrante(
	id serial PRIMARY KEY,
	nome VARCHAR(50),
        dataDeNascimento DATE,
	CPF VARCHAR(15)
);

CREATE TABLE banda(
	id SERIAL PRIMARY KEY,
	localDeOrigem VARCHAR(100),
	nomeFantasia VARCHAR(100)
);
CREATE TABLE integrante_banda(
	id_banda int,
	id_integrante int,
	FOREIGN KEY (id_banda) REFERENCES banda(id) ON DELETE RESTRICT,
	FOREIGN KEY (id_integrante) REFERENCES integrante(id) ON DELETE RESTRICT,
	PRIMARY KEY(id_banda,id_integrante)
);
```
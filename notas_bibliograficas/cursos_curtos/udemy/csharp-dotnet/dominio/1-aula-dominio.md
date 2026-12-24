---
Date: 2026-12-16
tags:
  - tecnologia/autodidata/udemy
  - tecnologia/autodidata/udemy/csharp
---
# Resumo da nota:
no máximo 350 caracteres no resumo.
exemplo de tamanho:
Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged.

# Tópicos:

comando para criar o sumário automaticamente: 
table of contents: Create table of contents


# Explicação dos tópicos:
comando para criar solução:
``` bash
dotnet new solution
```


vou anotar porque quero anotar... kkkk

explicação de arquitetura de camadas:
quando foi criado:
- criado em 2003 no livro domain driver design do autor erick evans


a entidade deve ser auto suficiente, as validação de campos e libs que fazem a mesma devem ser auto contidas dentro da classe entidade.


apenas para fins educacionais
classe abstrata:
![[Pasted image 20261217212629.png]]
classe filha, classe que herda a classe abstrata:
![[Pasted image 20261217212701.png]]
private set, porque ela só pode ser alterada por métodos disponibilizados dentro da classe, evita de o usuário fazer:
user.Name = "João#gmail.com"

- **Objetos** _escondem_ seus dados por trás de abstrações e _expõem funções_ que operam sobre esses dados.

- **Estruturas de dados** _expõem_ seus dados diretamente e _não têm funções_ relevantes (apenas guardam valores).


## construindo uma entidade: 
![[Pasted image 20261218221752.png]]



tem que inicializar o _errors se não ele dá erro porque ele nunca foi inicializado como variável no contexto
![[Pasted image 20261218222101.png]]
- referente a classe Base, lá em cima


### práticas ruins
entidade anemica:![[Pasted image 20261224145147.png]]
- é uma entidade que só tem propriedades e não tem propriedades.



### práticas boas:
![[Pasted image 20261224145802.png]]

- o protected é para ser usado pela própria classe


métodos de acesso:![[Pasted image 20261218221916.png]]
- Validate() é abstração da base



- não esqueça de instanciar a propriedade Errors no classe que herda a classe Base![[Pasted image 20261217212252.png]]



as validações de uma classe devem ser validadas em um arquivo a parte
ex: 
para a entidade User(que está em user.cs) que herda da entidade base(que está em base.cs), você cria um UserValidator(que está no arquivo userValidator.cs) dentro de uma basta Validators.

- o bastractValidator vem da lib FluentValidation:
- exemplo de validator:
![[Pasted image 20261224151936.png]]

- o Matches é uma validação que permite validar regex:
  ![[Pasted image 20261224152143.png]]

aplicando a classe userValidator a entidade User:
![[Pasted image 20261224154732.png|759]]
- não esqueça de importar as coisas:
![[Pasted image 20261224154701.png]]





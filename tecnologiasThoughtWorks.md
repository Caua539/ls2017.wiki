## Anemic REST  

Nativamente desenvolver serviços que simplesmente expõem modelos de dados estáticos e hierárquicos através de URLs com modelos, resultarão em uma implementação REST anêmica. Em um domínio ricamente modelado, o REST deve permitir mais do que a busca de dados repetitivos simples. Em uma arquitetura RESTful totalmente desenvolvida, eventos de negócios e conceitos abstratos também são modelados como recursos, e a implementação deve fazer uso efetivo de hipertexto, relacionar relações e tipos de mídia para maximizar o desacoplamento entre serviços. Este antipattern está intimamente relacionado com o padrão do modelo de domínio anêmico e resulta em serviços que são baixos no modelo Richardson Maturity.

Link: https://www.thoughtworks.com/pt/radar/techniques/anemic-rest

## spec-based codegen  

Uma prática que nos referimos como código-fonte baseado em especificações(spec-based codegen) é quando desenvolvedores que geram código a partir de especificações API escritas em Swagger ou RAML. Embora essas ferramentas sejam muito úteis para direcionar o design das APIs e para extrair a documentação, advertimos contra o tentativo atalho de simplesmente gerar o código do cliente diretamente dessas especificações. As chances são de que tal código seja difícil de testar e manter.

Link: https://www.thoughtworks.com/pt/radar/techniques/spec-based-codegen

## Pa11y  

O Pa11y é um testador de acessibilidade automático que pode ser executado a partir da linha de comando e ser incorporado em um pipeline de compilação.

Link: http://pa11y.org/

## Claudia  

Claudia é uma ferramenta que automatiza a implantação das funções da AWS Lambda escritas em JavaScript e as configurações associadas do Gateway da API. Ele fornece padrões razoáveis, e nossas equipes descobriram que permite que eles comecem rapidamente com micro-serviços com base em Lambda.

Link: https://claudiajs.com/

##  Quick and Nimble 

É um framework de testes unitários que faz uso do BDD (Behavior-driven development). Ao empregar o BDD, seus testes são mais legíveis e de fácil compreensão. É utilizado para a elaboração de testes em Objective-c e Swift, possuindo suporte para testes assíncronos.  

Link: https://github.com/Quick/Nimble
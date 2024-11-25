# Testes Unitários

## Introdução

Para um sistema como o nosso, é preciso garantir ao cliente que todas as funcionalidades operam como esperado e estão prontas para serem usadas pelo usuário final. Portanto é necessário que cada funcionalidade tenha no mínimo um teste, e posteriormente haja testes que envolvam mais que uma funcionalidade, também chamados de testes unitários e testes de integração. 

Portanto, abaixo definimos alguns padrões e requisitos que os testes devem seguir.

## Metodologia e Ferramentas

Por conta do nosso sistema utilizar Typescript em toda a sua estrutura, optamos por utilizar a ferramenta Jest para que pudessemos testar nosso produto.

Além disso, utilizamos também a metodologia TDD (Test-Driven Development), que consiste em desenvolver um Teste antes da funcionalidade em si, e ir aperfeiçoando o código junto do teste. Garantindo assim, maior garantia sobre o produto final.


## Padrões dos Testes

Como equipe, definimos diversos padrões que devem ser seguidos pelos desenvolvedores para garantir qualidade ao sistema. 

### Como criar seu teste (Antes de desenvolver a funcionalidade)

1. Vá até a raiz do projeto e procure a pasta "__tests__".
2. Entre na pasta "__tests__", entre na pasta "units" e crie uma nova pasta com o nome da sua branch.
3. Com a pasta criada, crie no mínimo um arquivo referente a funcionalidade a ser testada com .test.tsx no final. Exemplo abaixo.
4. Com o teste criado, passe a desenvolver a funcionalidade de forma que o teste possa retornar um resultado positivo.
5. Quando o teste tiver um resultado positivo, veja se não não é necessário refazer o teste e repetir o ciclo.
6. Caso a funcionalidade tenha atingido a qualidade esperada, teste localmente todos os testes, para evitar qualquer problema futuro.
7. Por fim, quando fizer o Pull Request para a branch development, verifique se todos os testes correrão como esperado antes de liberar o merge.

* Exemplo de organização das pastas abaixo:

Raiz  -> __tests__ -> units -> Feat/Resposta-Visual-dos-alerta -> AlertAlarm.test.ts
          
Seguindo esse padrão, podemos garantir maior qualidade aos testes que serão desenvolvidos.

### Utilização de Simuladores nos Testes

Para que os testes façam sua verificação de forma inidividual, é comum utilizar propriedades que simulem outras funcioanlidades. No jest, podemos utilizar o termo "Mock" para simular um dado retirado do banco de dados, ou então uma chamada de outra parte do sistema que possui um teste próprio. Porém essa funcionalidade deve ser utilizada de forma responsável, pois é possível inutilizar certos testes se mal utilizado

Caso alguém seja pego usando essa ferramenta de forma indevida, o progesso da task em questão é anulado, e é necessário começar tudo denovo, pois a qualidade dessa função e do sistema como um todo foi prejudicada. 

### Ambiente de Teste

Por conta da falta de gerenciamento de tempo por parte da equipe, utilizamos o espaço do CI, proporcionado pelo Github Actions, para executar os testes de forma padrão. Ou seja, independente de um desenvolvedor testar o codigo localmente, quando houver um Pull Request para a development, todos os testes unitários serão iniciados. Assim como, quando houver um Pull Request para a Main, os testes unitários e de Integração serão iniciados.

Em ambos os casos, se houver algum conflito, o Pull Request será interrompido e deverá ser função do desenvolvedor corrijir os problemas apresentados, até que os testes sejam aprovados.

## Script de Testes

Para executar os testes, primeiro é necessário clonar o repositório e instalar as dependencias, assim como já foi descrito em outras áreas da documentação

```
npm install
```

Para inicar todos os testes, é só digitar no terminal:
```
npm test
```

O esperado, até o momento atual (25/ 11), é que o sistema conte com cerca de 10 testes, tendo uma cobertura de menos de 20% do sistema. Porem os testes que forem feitos garantem que os reuqisitos desenvolvidos até a ultima sprint estejam funcionado quando forem entregues ao cliente.

# Testes de Integração

Os testes de integração são tão importantes quanto os unitários, já que garantem a qualidade e segurança da comunicação entre uma funcionalidade e outra dentro do sistema.

Graças a testes como esse, podemos ter uma experiencia mais próxima do usuário e evitar certos erros que passariam sem os testes de integração.

## Padrões de testes

Os testes de integração são feitos, até certo ponto, de forma semelhante aos testes unitários, porem há algumas diferenças principais.

### Como criar seu teste (Antes de desenvolver a funcionalidade)

1. Vá até a raiz do projeto e procure a pasta "__tests__".
2. Entre na pasta "__tests__", entre na pasta "integration" e crie uma nova pasta com o nome do que será testado.
3. Com a pasta criada, crie no mínimo um arquivo referente a funcionalidade a ser testada com .test.tsx no final. Exemplo abaixo.
4. Com o que será testado em mãos, crie um teste que avalia não somente a comunicação de dois serviços ou funcionalidades, mas que tambem veirfique a qualidade de segurança da comunicação.
5. Com os testes feitos e tendo tido um resultado positivo localmente, suba os códigos para a branch Feat/ Testes-Integração e faça um Pull Request para a development.
6. Verifique se o resultado do CI será como esperado, e se for faça o merge na branch de development e avise a equipe via Whatsapp do novo teste de integração


* O objetivo final, conforme for possivel, é aumentar ao máximo a cobertura de testes unitários e de integração, garantindo maior qualidade ao sistema.
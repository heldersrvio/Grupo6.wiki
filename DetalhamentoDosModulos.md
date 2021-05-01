# Detalhamento dos Módulos

## Camada de Visualização

![Diagrama da Camada de Visualização](https://i.imgur.com/Qwv9pBi.png)

A camada de Visualização é subdivida em três módulos: Navegação, Contas e Produtos. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte 'Filtragem e busca' lida com a navegação pela categoria de produtos, aplicação de filtros e a busca por um produto específico pelo usuário. As partes de Notificação e Mensagem não constituiem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo Contas é subdivido nas partes Transações e Perfil. A parte de Transações é responsável pelas visualizações centradas no histórico de transações do usuário enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações.

O módulo Produtos é subdivido em Cadastro de venda, Produto e Carrinho. O Cadastro de venda é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Produto é responsável pelas visualizações partindo do ponto de vista do comprador. A parte do Carrinho embarca as visualizações do carrinho de compras de um usuário, até a finalização da compra.

Os módulos não se comunicam entre si diretamente, porém partes do mesmo módulo podem interagir umas com outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal.

## Camada da Lógica

![Diagrama da Camada da Lógica](https://i.imgur.com/ondH3UJ.png)

Os módulos da camada Lógica correspondem às principais classes de dados do produto. Cada um deles é responsável pela lógica relacionada àquela classe específica. Eles todos fazem parte de uma estrutura Lógica maior, que é responsável por, então, distribuir suas verificações e operações aos módulos adequados e, então, comunicar-se com a camada de Visualização ou a camada de Dados ou receber os resultados dos módulos.

## Camada de Dados

A camada de Dados é bem mais atômica que as outras duas. Embora o banco de dados esteja dividido de forma similar à da camada Lógica, toda a comunicação com este pelo front-end fa aplicação ocorrerá por meio de uma única interface.

## Padrões de Projeto

A interface que os componentes da camada de Visualização esperam receber nem sempre corresponde às interfaces retornadas pela camada da Lógica. Pode haver, por exemplo, informação que é desnecessária para determinado componente ou um tipo de dado que é definido de forma diferente dentro do componente por questões de legibilidade ou prevenção de confusão com outros tipos de dados. Por tal razão, foi escolhido o padrão estrutural **Adapter**.

Além disso, um padrão que é utilizado em praticamente todos os componentes da camada de Visualização é o padrão comportamental **State**, que serve para alterar o comportamento da interface conforme as mudanças iniciadas pelo usuário ou por outras camadas. Esse padrão é implementado nativamente pelo framework React.
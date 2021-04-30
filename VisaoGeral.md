# Visão Geral

![Diagrama da VisaoGeral]
(https://i.imgur.com/ICdIW0u.png)

O sistema do Brechonline segue o padrão arquitetural em camadas. Nesse casos, três camadas foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com que o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los adequadamente (geralmente, chamando uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados).

A camada da Lógica é responsável por implementar as regras da aplicação e verificar a validade ou invalidade das ações que os usuários tentam tomar. Por exemplo, a camada da Lógica deve verificar se um determinado produto já não foi comprado ou retirado pelo vendedor quando um outro cliente tenta comprá-lo.

A camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três camadas deverá se dar apenas nas direções indicadadas pelo diagrama. Isto é, a camada de Visualização não pode interagir com a camada de Dados diretamente, é sempre necessária a intervenção da camada Lógica. A razão disso se dá pelo fato de que, por descuido ou até por malícia, um cliente pode tentar alterar os dados da aplicação de forma que as regras desta sejam violadas; assim, a camada Lógica deve primeiro verificar a validade de uma determinada operação antes de passá-la para a camada de Dados.

Para ilustrar, um exemplo: digamos que um cliente clique no botão de 'Comprar' de um determinado produto. A camada de Visualização receberá o evento e enviará os dados do cliente, assim como os dados do produto e da operação desejada (comprar) para a camada da Lógica. Esta, por sua vez, verifica se aquele usuário pode realmente fazer a compra daquele produto; em caso afirmativo, ela enviará uma requisição para a camada de Dados para que seja registrada a compra no banco de dados. Após registrada a compra no banco de dados, a camada de Dados comunica à camada Lógica o sucesso da operação e esta requisita à camada de Visualização que atualize a interface em conformidade com os dados atualizados (como, por exemplo, por desabilitar o botão 'Comprar' e exibir uma mensagem ao usuário declarando o sucesso de sua compra).

## Camada de Visualização

![Diagrama da Camada de Visualização]
(https://i.imgur.com/Qwv9pBi.png)

A camada de Visualização é subdivida em três módulos: Navegação, Contas e Produtos. Todos esses módulos ficam contidos dentro de uma Visualização Principal, que acompanha o usuário para onde ele for na aplicação.

O módulo de Navegação é subdividido nas partes Página Inicial, Filtragem e busca, Notificações e Mensagens. Essas partes não necessariamente são separadas umas das outras: elas foram assim divididas porque lidam, cada uma, com conceitos particulares que merecem uma especialização maior. As partes também podem incluir mais de um componente ou página (relacionados entre si). A parte 'Filtragem e busca' lida com a navegação pela categoria de produtos, aplicação de filtros e a busca por um produto específico pelo usuário. As partes de Notificação e Mensagem não constituiem páginas completas, mas apenas abas onde o usuário pode ver suas notificações e interagir com outros usuários por meio de mensagens, respectivamente.

O módulo Contas é subdivido nas partes Transações e Perfil. A parte de Transações é responsável pelas visualizações centradas no histórico de transações do usuário enquanto que a parte de Perfil abarca a exibição de informações de conta do usuário e de suas configurações.

O módulo Produtos é subdivido em Cadastro de venda, Produto e Carrinho. O Cadastro de venda é responsável pelas visualizações do produto do ponto de vista do vendedor, enquanto que a parte de Produto é responsável pelas visualizações partindo do ponto de vista do comprador. A parte do Carrinho embarca as visualizações do carrinho de compras de um usuário, até a finalização da compra.

Os módulos não se comunicam entre si diretamente, porém partes do mesmo módulo podem interagir umas com outras sem um intermediário. A comunicação entre módulos diferentes, caso necessário, se dá pelo intermédio da Visualização Principal.

## Camada da Lógica

![Diagrama da Camada da Lógica]
(https://i.imgur.com/ondH3UJ.png)

Os módulos da camada Lógica correspondem às principais classes de dados do produto. Cada um deles é responsável pela lógica relacionada àquela classe específica. Eles todos fazem parte de uma estrutura Lógica maior, que é responsável por, então, distribuir suas verificações e operações aos módulos adequados e, então, comunicar-se com a camada de Visualização ou a camada de Dados ou receber os resultados dos módulos.

## Camada de Dados

A camada de Dados é bem mais atômica que as outras duas. Embora o banco de dados esteja dividido de forma similar à da camada Lógica, toda a comunicação com este pelo front-end fa aplicação ocorrerá por meio de uma única interface.

## Outros

Utiliza-se a biblioteca [date-fns](https://date-fns.org) para a formatação de dados. Além disso, o sistema também oferece ao usuário a opção de autenticar-se com sua conta do Google ou do Facebook, portanto a aplicação interage com os serviços de autenticação providos por esses plataformas para que isso seja implementado.
# Diagrama de Implantação

![Diagrama Completo](https://i.imgur.com/rYDy5dr.png)

Conforme explicado na página da Visão Geral, a aplicação é dividida em três camadas principais: Camada de Visualização, Camada da Lógica e Camada de Dados. No diagrama acima a Camada da Lógica encontra-se na parte direita, envolta por uma elipse amarela, enquanto que a Camada de Dados é representada pela classe de cor laranja, Firebase.js, no centro e na parte esquerda se encontra a Camada de Visualização.

## Diagrama da Camada da Lógica

![Diagrama da Camada da Lógica](https://i.imgur.com/ylMumQ2.png)

A camada de Lógica é composta de cinco unidades: UserLogic, ProductLogic, TransactionLogic, Q&ALogic e MessageLogic. Cada uma delas implementa todas as funções associadas aos casos de uso que se encontram dentro de sua circunferência. Por exemplo, UserLogic oferece a função addNewUser como interface para que a página de criação de contas interaja com o banco de dados. A implementação das unidades dessa camada se dá por meio de objetos JavaScript, que são gerados por *factory functions*.

## Diagrama da Camada de Dados e do *reducer*

![Diagrama da Camada de Dados e do reducer](https://i.imgur.com/JqlRUz8.png)

O reducer é um objeto JavaScript à parte, também gerado por uma *factory function*, que se encarrega da persistência de um estado global para a aplicação. Para esse caso, ele é responsável por atualizar as informações do usuário mantidas no estado sempre que o usuário for logado ou sair da aplicação.

A camada de Dados é implementada pelo objeto Firebase.js, que é responsável por todas a comunicação com o banco de dados. Nesse objeto, há funções responsáveis por ler e escrever nos atributos de cada uma das classes do banco de dados. Essas funções servem como interface com a camada da Lógica, que decide como utilizá-las.

## Diagrama da Camada de Visualização

A camada de Visualização possui três partes principais: Produtos, Navegação e Contas. Ela é implementada por meio de componentes React. Existem também certos componentes que não pertencem a uma parte específica, pois são comuns a todas elas. Os atributos presentes nas classes dos diagramas abaixo representam os *props* dos componentes para que isso se aplica.

As setas indicam que um certo componente contém um outro. Elas apontam na direção pai->filho.

### Visualização Principal

![Visualização Principal](https://i.imgur.com/MDzpm3I.png)

O componente TopBar.js, ou seja, a barra que fica no topo da página, fornece um meio para o usuário navegar facilmente para diversas partes do site. Ele conta com os componente-filho SearchBar.js (que, por sua vez, tem um componente-filho SearchBarResult.js), NotificationsTab.js, CartPreview.js e MessagesTab.js.

Há também o componente Ad.js, que representa o meio de o site exibir anúncios curados a cada usuário em várias páginas diferentes.

### Navegação

![Navegação](https://i.imgur.com/jK5oUGo.png)

A parte de Navegação da Visualização conta com três componentes principais: HomePage.js, SearchPage.js e CategoryPage.js. Todos eles fazem uso do compoennte ProductPreview.js para apresentar as informações principais dos produtos aos usuários.

### Produtos e Contas

![Produtos e Contas](https://i.imgur.com/RJMGKrw.png)

A área esquerda embarca os componentes da parte de Produtos e a área direita, das Contas. A parte de Produtos tem um componente CartPage.js, para a página do carrinho de compras, um componente RegisterProductPage.js, para a página de adição de um novo produto e um componente ProductPage.js, que corresponde às paginas dos produtos. Este último conta com dois componentes-filho: Q&AArea.js, para a seção de dúvidas, e AboutSellerArea.js, para as informações do vendedor.

A parte das Contas possui os componentes ProfilePage.js (para o perfil do usuário), TransactionHistoryPage.js (com um componente-filho TransactionItem.js) e os componentes LogInPage.js e SignUpPage.js.
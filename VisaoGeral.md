# Visão Geral

![Diagrama da VisaoGeral](https://i.imgur.com/ICdIW0u.png)

O sistema do Brechonline segue o padrão arquitetural em camadas. Nesse casos, três camadas foram adotadas: Visualização, Lógica e Dados.

A camada de Visualização representa a interface com que o cliente da aplicação interagirá. Ela é responsável por exibir os dados da aplicação de forma inteligível e intuitiva pelo cliente, além de receber os eventos acionados por esse e tratá-los adequadamente (geralmente, chamando uma outra entidade, mas também é possível que os eventos alterem apenas a visualização e não os dados).

A camada da Lógica é responsável por implementar as regras da aplicação e verificar a validade ou invalidade das ações que os usuários tentam tomar. Por exemplo, a camada da Lógica deve verificar se um determinado produto já não foi comprado ou retirado pelo vendedor quando um outro cliente tenta comprá-lo.

A camada de Dados interage com o banco de dados da aplicação diretamente. Ela pode ler, alterar ou deletar os dados da aplicação.

A comunicação entre as três camadas deverá se dar apenas nas direções indicadadas pelo diagrama. Isto é, a camada de Visualização não pode interagir com a camada de Dados diretamente, é sempre necessária a intervenção da camada Lógica. A razão disso se dá pelo fato de que, por descuido ou até por malícia, um cliente pode tentar alterar os dados da aplicação de forma que as regras desta sejam violadas; assim, a camada Lógica deve primeiro verificar a validade de uma determinada operação antes de passá-la para a camada de Dados.

Para ilustrar, um exemplo: digamos que um cliente clique no botão de 'Comprar' de um determinado produto. A camada de Visualização receberá o evento e enviará os dados do cliente, assim como os dados do produto e da operação desejada (comprar) para a camada da Lógica. Esta, por sua vez, verifica se aquele usuário pode realmente fazer a compra daquele produto; em caso afirmativo, ela enviará uma requisição para a camada de Dados para que seja registrada a compra no banco de dados. Após registrada a compra no banco de dados, a camada de Dados comunica à camada Lógica o sucesso da operação e esta requisita à camada de Visualização que atualize a interface em conformidade com os dados atualizados (como, por exemplo, por desabilitar o botão 'Comprar' e exibir uma mensagem ao usuário declarando o sucesso de sua compra).

## Outros

Utiliza-se a biblioteca [date-fns](https://date-fns.org) para a formatação de dados. Além disso, o sistema também oferece ao usuário a opção de autenticar-se com sua conta do Google ou do Facebook, portanto a aplicação interage com os serviços de autenticação providos por esses plataformas para que isso seja implementado.
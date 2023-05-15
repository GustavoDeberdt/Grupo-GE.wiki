![Blank diagram](https://github.com/GustavoDeberdt/Grupo-GE/assets/111803994/63ad4cc0-741d-49c9-a660-aa07ef166abb)


Componentes:
GerenciadorBuscaEquipe: responsável pelo processo de montar equipes, necessita do componente “AlgoritmoFormaçãoEq” que é responsável por juntar as informações dos formulários e encontrar usuários compatíveis. Para fazer isso ele precisa do “GeradorFormularios” responsável pelos formulários da busca, o componente “AlgoritmoFormaçãoEq” necessita do SGBD para ter acesso ao banco de dados e suas informações.

GerenciadorPosts: responsável pelos posts de forma geral, tanto a parte de postar conteúdo como a parte da visualização desse conteúdo no feed de outros usuários, ele necessita do componente “GerenciadorContas” que é responsável por gerenciar as novas contas criadas pelos usuários, para isso precisa do componente SGBD para ter acesso ao banco de dados.

GerenciadorEquipe: Responsável por gerenciar os processos relacionados as várias equipes no sistema, necessita do SGBD para ter acesso ao banco de dados e obter informações das equipes.

Autenticador: Responsável pela autenticação dos usuários logados, necessita do SGBD para ter acesso ao banco de dados e suas informações.

GerenciadorChat: Responsável por gerenciar o chat privado com outros usuários fora das equipes, necessita do SGBD para acessar o banco de dados e ter acesso às informações dos usuários.

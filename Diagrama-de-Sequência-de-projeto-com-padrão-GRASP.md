
![image](https://user-images.githubusercontent.com/111803994/236703518-1a182f90-1294-4ec9-b268-c73876748e98.png)

No nosso diagrama de sequência é sobre o caso de uso “buscar equipes”, nos utilizamos os padrões:

Criador: A classe controladora BuscaEq criou a classe BuscaEq que criou a classe Equipe que por sua vez criou a classe chat Equipe, utilizamos esse padrão para manter o baixo acoplamento, garantindo alta coesão.

Acoplamento Baixo: Utilizamos o acoplamento baixo para evitar muitas mudanças no caso de alguma modificação em alguma classe, assim como manter um simples entendimento e aumentar o potencial de reutilização, nos buscamos deixar as classes o mais independente o possível nesse projeto.

Controlador:  Nós criamos a classe controladora BuscaEq que serve como uma construção artificial para apoiar a execução das tarefas, essa é a classe que recebe e trata as mensagens de operações do sistema, esse padrão também aumenta o potencial de reutilização.

Coesão alta: Nesse projeto tentamos deixar as responsabilidades de todas as classes o mais definidas o possível, assim deixando a compreensão do projeto mais simples, além de apoiar o baixo acoplamento. 

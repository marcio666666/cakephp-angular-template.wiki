CakePHP + AngularJS
===================

O objetivo desta aplicação é servir como um ponto de partida para que qualquer desenvolvedor possa criar facilmente uma aplicação REST utilizando o framework CakePHP.

Para realizar essa tarefa, uma aplicação REST é subdividida em duas partes lógicas: **back-end** e **front-end**.

Sobre o back-end
-----------------
O back-end é responsável por processar as requisições do usuário feitas ao front-end.
Para que o desenvolvedor possa obter o melhor aproveitamento da aplicação precisa conhecer o mínimo de:
1. PHP baseado no framework CakePHP (será utilizada a versão 1.3)
2. Banco de dados MySQL

Sobre o front-end
-----------------
O front-end é responsável por coletar a entrada do usuário e processá-la para adequá-la à especificação em que o back-end possa utilizar.
1. HTML5 (Exibição da informação)
2. Javascript baseado no framework AngularJS (Processamento da informação)
3. CSS baseado no framework Bootstrap (Apresentação da informação)

##Tarefas para fazer
* [X] Instalar o banco MySQL
* [X] Instalar o CakePHP v1.3
* [X] Preparar o ambiente REST
* [ ] Instalar o template SB Admin v2 para AngularJS
* [ ] Criar o bake template para criar o CRUD exportável para uso com o SB Admin

##Notas importantes
> Para poder requisitar dados no ambiente REST, o padrão da URL deve ser:
> https://[host]/[appdir]/[controller]/[action]/page:[page_number].[extension].
> Ex.: https://localhost/myapp/users/index/page:3.json
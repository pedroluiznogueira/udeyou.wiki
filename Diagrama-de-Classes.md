# Camadas

* **domain** <br>
  Camada com nossas Entidades que vão ou não se tornar uma tabela de banco de dados.

* **controller** <br>
  Camada responsável pelo contato direto ao que é externo à apicação, receber requisições e devolver respostas necessárias

* **service** <br>
  Camada responsável pela lógica de negócio, realizar algum tipo de lógica com as informações passadas entre **controller** -> **repository** & **repository** -> **controller**

* **repository** <br>
  Camada responsável por persistir e buscar dados no Banco de Dados

* **security** <br>
  Camada responsável pela segurança do sistema

* **config** <br>
  Camada responsável por integrar serviços externos, como o **gmail** e **aws**.


***


# Diagrama de classes do projeto

* Diagrama do monolito

<img src="https://udeyou.s3.sa-east-1.amazonaws.com/diagramaclasses.png">

* Diagrama de classes do microserviço

<img src="https://udeyou.s3.sa-east-1.amazonaws.com/diagramaclasse-micropng.png">
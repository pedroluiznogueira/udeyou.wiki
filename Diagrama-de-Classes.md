# Camadas - Front-end

* **components** <br>
  Camada responsável pelos componentes Angular da aplicação

* **models** <br>
  Camada responsável por conter as entidades da aplicação, que são objetos manipulados pelo projeto.

* **services** <br>
  Camada responsável por fazer a comunicação com as API's

# Diagrama de classes do projeto - Front-end
  
  Devido a robustês do projeto, achamos melhor separar este diagrama externamente, podendo ser acessado em <br>
  <a href="https://drive.google.com/file/d/1gbkGPVQdXeZjGRf3LN78DCofvjtE_04s/view?usp=sharing">Diagrama de classes da aplicação front-end</a>

***


# Camadas - Back-end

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

# Diagrama de classes do projeto - Back-end

* Diagrama do monolito

<img src="https://udeyou.s3.sa-east-1.amazonaws.com/diagramaclasses.png">

* Diagrama de classes do microserviço

<img src="https://udeyou.s3.sa-east-1.amazonaws.com/diagramaclasse-micropng.png">


***
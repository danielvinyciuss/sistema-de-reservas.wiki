# Projeto Arquitetural 
O sistema foi desenvolvido utilizando a arquitetura em camadas, mais especificamente MVC (Model-View-Controller), separando bem a parte de interface, regras de negócio e persistência dos dados. Essa organização permitiu maior clareza no código e facilitou futuras manutenções. A comunicação com o banco de dados PostgreSQL foi feita por meio de repositórios, enquanto o backend em Java (Spring Boot) ficou responsável por gerenciar as regras de reserva e validações.  
<img width="712" height="322" alt="Arquitetura drawio" src="https://github.com/user-attachments/assets/71291f9c-6d52-4a84-beb1-98dbd634abeb" />

# Componentes

Os principais componentes do sistema foram divididos da seguinte forma:

* Entidade (Entity)  
* GUI  
* Controle (Controller)  
* Serviço (Service)  
* Repositório (Repository)  

Há também componentes auxiliares, divididos da seguinte forma:  
  
* DTO  
* Mapeador (Mapper)  
<img width="551" height="246" alt="Diagrama de pacotes drawio" src="https://github.com/user-attachments/assets/73a0eea3-ce2b-4307-95cc-4f31b97f6d5e" />  

## Entidade
O componente de entidade armazena os modelos de dados do sistema. Nele são definidas as classes: Usuário, Sala e ReservaSala. Tanto em Sala quanto ReservaSala temos uma classe auxiliar com o sufixo PK. Esta classe define os atributos de chave primária da entidade respectiva no banco de dados.  
<img width="351" height="314" alt="Diagrama sem nome drawio (1)" src="https://github.com/user-attachments/assets/34bc57d5-0bf4-47cc-939e-ce5f6b4f7281" />  

---

## Repositório  

Neste componente é definido as interfaces para a comunicação entre o backend e o banco de dados. A comunicação é realizada pelo framework Spring Boot pelo uso de Repositórios Jpa. As entidades criadas são utilizadas como modelo para as tabelas existentes no banco de dados.  
<img width="376" height="269" alt="Diagrama sem nome drawio (2)" src="https://github.com/user-attachments/assets/35c147cf-5c58-49bf-97d0-81e36ba17fec" />

---

## Serviço
Neste componente é realizado a lógica do sistema, da mesma forma que cada entidade apresenta um repositório (Conexão) com o banco de dados, cada entidade possui um serviço correspondente que utiliza desta conexão para realizar consultas. O serviço é chamado pelo controle de acordo com o metodo HTTP requisitado.  
<img width="241" height="320" alt="Diagrama sem nome drawio (4)" src="https://github.com/user-attachments/assets/c260df3a-4d29-41ec-9724-e5a2378fc4c7" />


---

## Controle
Este componente representa a interface de comunicação entre o sistema e a interface gráfica. No controle é definido os endpoints e os métodos HTTP esperados (GET, POST e DELETE). Ele é responsável por receber requisições e enviar as respostas correspondentes.  
<img width="340" height="450" alt="Diagrama sem nome drawio (3)" src="https://github.com/user-attachments/assets/06bf00fc-a9ce-4160-b052-6571b2d61b01" />

---

## GUI  

Neste componente é construído a interface gráfica e sua conexão ao backend via API. A API faz as requisições HTTP de acordo com o comportamento do usuário e os eventos gerados dentro da interface gráfica. Desenvolvida com "java.swing" apresenta uma aparência simples, porém eficiente.   
<img width="561" height="370" alt="Diagrama sem nome drawio (1)" src="https://github.com/user-attachments/assets/175d06af-1b8f-4639-9674-361efa2bec12" />

---


## Banco de Dados

O Banco de dados é o componente principal de nossa aplicação, é responsável por fornecer e armazenar os dados a serem utilizados e mostrados na interface gráfica. Toda ação tratada no sistema tem impacto no banco de dados. O banco de dados também fornece meios de manter a integridade das informações.

---

# Componentes Auxiliares

## DTO

DTO (Data Transfer Object) foi uma classe criada para cada entidade para ser utilizada como objeto de transferência entre a aplicação, a interface gráfica e o banco de dados. A conversão entre objetos é realizada pela classe Mapper.

--- 

## Mapper

O mapper é um componente utilizado para realizar a conversão entre tipos de objetos, de Entidade para EntidadeDTO e vice-versa. É um componente utilizado dentro do serviço de cada entidade.

---

# Propriedades e princípios

O grupo buscou aplicar princípios de organização, reuso e baixo acoplamento, garantindo que as partes do sistema fossem independentes e fáceis de compreender. A clareza do código também foi uma preocupação, com nomes de classes e métodos objetivos, o que ajudou a manter o projeto coeso.

# Métricas
### Relatório gerado por Jdepend:

| Pacote                        | Classes Totais (TC) | Classes Concretas (CC) | Classes Abstratas (AC) | Dependências Recebidas (Ca) | Dependências Geradas (Ce) | Abstração (A) | Instabilidade (I) | Distância da Linha Principal (D) |
| ----------------------------- | ----------------- | -------------------- | -------------------- | --------------------------- | ----------------------- | ------------- | ----------------- | -------------------------------- |
| **net.apps.rsapp**            | 1                 | 1                    | 0                    | 0                           | 2                       | 0%            | 100%              | 0%                               |
| **net.apps.rsapp.controller** | 3                 | 3                    | 0                    | 0                           | 4                       | 0%            | 100%              | 0%                               |
| **net.apps.rsapp.dto**        | 3                 | 3                    | 0                    | 3                           | 2                       | 0%            | 40%               | 60%                              |
| **net.apps.rsapp.entity**     | 3                 | 3                    | 0                    | 3                           | 4                       | 0%            | 57%               | 43%                              |
| **net.apps.rsapp.gui**        | 15                | 15                   | 0                    | 0                           | 3                       | 0%            | 100%              | 0%                               |
| **net.apps.rsapp.mapper**     | 3                 | 3                    | 0                    | 3                           | 1                       | 0%            | 75%               | 25%                              |
| **net.apps.rsapp.repository** | 3                 | 3                    | 0                    | 1                           | 4                       | 0%            | 80%               | 80%                              |
| **net.apps.rsapp.service**    | 4                 | 4                    | 0                    | 1                           | 8                       | 0%            | 89%               | 64%                              |

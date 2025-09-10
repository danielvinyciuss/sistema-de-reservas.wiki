O sistema foi desenvolvido utilizando a arquitetura em camadas, separando bem a parte de interface, regras de negócio e persistência dos dados. Essa organização permitiu maior clareza no código e facilitou futuras manutenções. A comunicação com o banco de dados PostgreSQL foi feita por meio de repositórios, enquanto o backend em Java (Spring Boot) ficou responsável por gerenciar as regras de reserva e validações.

Os principais componentes do sistema foram divididos da seguinte forma:

Módulo de Usuários: responsável pelo cadastro, login e autenticação.

Módulo de Reservas: gerencia a criação, alteração e cancelamento das reservas de salas e equipamentos.

Módulo de Relatórios: permite a consulta de histórico e acompanhamento do uso das salas.

Banco de Dados: armazena todas as informações de usuários, reservas e registros históricos.

Durante o desenvolvimento, foram criados diagramas para representar a estrutura e a comunicação entre as partes do sistema. O diagrama de arquitetura mostra a separação entre interface, backend e banco de dados. Já os diagramas de classes e componentes representam a relação entre as entidades (Usuário, Sala, Reserva e Equipamento) e suas funcionalidades.

Além disso, o grupo buscou aplicar princípios de organização, reuso e baixo acoplamento, garantindo que as partes do sistema fossem independentes e fáceis de compreender. A clareza do código também foi uma preocupação, com nomes de classes e métodos objetivos, o que ajudou a manter o projeto coeso.
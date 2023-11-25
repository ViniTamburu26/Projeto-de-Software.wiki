
# Dicionário

***

**Individuo em Situação de Vulnerabilidade** 

-->Classe para representar um individuo em situação de vulnerabilidade.
* _Id_Individuo_
* _Nome_
* _Idade_
* _Gênero_
* _NecessidadeEspecial_ ->  Qualquer necessidade ou condição especial do indivíduo, como restrições alimentares ou mobilidade reduzida.
* _SituaçãoDeVulnerabilidade_ ->  Uma descrição da situação de vulnerabilidade do indivíduo

***
**Assistente Social** 

--> Classe para representar o assistente social.
* _Id_Assistente_
* _Nome_
* _Telefone_
* _Email_ 

***
**Instituição** 

--> Classe para representar uma instituição.
* _Id_Instituicao_
* _Nome_
* _Endereco_
* _Telefone_
* _Email_
* _TipoDeInstituicao_ -> O tipo de instituição (ONG, governo, instituição de caridade, etc.)

***
**Solicitação Atendimento Médico**

 --> Classe para representar uma solicitação de atendimento médico feita por um individuo, que pode ser atendida por um assistente social.
* _Id_solicitacao_
* _Id_solicitante_
* _Id_assistente_
* _DataDeSolicitacao_
* _DataDeAtendimento_
* _Descricao_ -> Uma descrição detalhada da solicitação, incluindo quaisquer informações relevantes.
* _TipoDeAssistencia_ -> O tipo específico de assistência solicitada (alimentação, abrigo, assistência médica, etc.).
* _RecursosNecessarios_
* _Estado_ -> O estado atual da solicitação (pendente, em andamento, concluída, etc.).

***
**Ponto de Apoio** 

-->Classe para representar um ponto de apoio gerenciado por uma instituição afiliada.
* _Id_
* _Endereco_
* _InfoDeContato_ 
* _HorarioDeFuncionamento_
* _Capacidade_
* _Funcionalidade_ --> Serviços e recursos disponíveis no ponto de apoio


***
**Abrigo** 

--> Subclasse de Ponto de Apoio, representa um abrigo que deve estar filiado à uma instituição, onde o usuário pode reservar sua estadia.
* _Capacidade_
* _VagasDisponiveis_

***
**Ponto de Distribuição de Alimento**

--> Subclasse de Ponto de Apoio, representa um ponto de distribuição de alimentos, onde o usuário pode retirar uma refeição (reservada ou não).
* _Cardapio_
* _RefeicoesDisponiveis_


***
**Ponto de Distribuição de água potável**

--> Subclasse de Ponto de Apoio, representa um ponto de distribuição de alimentos, onde o usuário pode beber água potável. Essa classe não utiliza necessita de reservas.
* _DisponibilidadeDeAgua_  

***
**Instalação Sanitária**

--> Subclasse de Ponto de Apoio, representa uma instalação sanitária, onde o usuário pode realizar atividades relacionadas a higiene pessoal (banheiros, banhos, escovação de dentes, etc.).
* _RecursosDisponiveis_
* _NumDeSanitarios_
* _NumDeChuveiros
* _KitsDeHigieneDisponiveis_

***
**Serviço**

 -->Classe para representar um serviço ofertado por uma instituição afiliada.
* _IdServico_
* _Nome_
* _Descricao_ -> Uma descrição detalhada do serviço, incluindo o que ele oferece e como é prestado.
* _Regulamento_ -> Qualquer regulamento interno ou regras que aqueles que desejam usufruir do serviço devem seguir.
* _Responsavel_ -> Instituição que oferta o serviço

***

**Estadia**

--> Subclasse de Serviço. Representa a estadia que um indivíduo pode reservar em um abrigo.

***
**Refeição**

--> Subclasse de Serviço. Representa a refeição que um indivíduo pode reservar em ponto de distribuição de alimento.

***

**Kit de higiene**

--> Subclasse de Serviço. Representa os kits de higiene que um indivíduo pode reservar em uma instalação sanitária.
***
**Evento**

--> Classe para representar um evento beneficente organizado por uma instituição.
* _Id_Evento_
* _Nome_
* _Data_
* _Hora_
* _Descricao_ --> Uma descrição detalhada do evento, incluindo seus objetivos e propósito.
* _Localizacao_
* _Responsavel_ --> Instituição responsável pela organização do evento

***
**Reserva**

--> Classe para representar as reservas que podem ser feitas no sistema (kits de higiene, refeição e estadia).
* _Data_
* _Horario_


***

# Diagrama de Classes
**Versão 1.0:**
![image](https://github.com/ViniTamburu26/Projeto-de-Software/assets/144508430/ce57431a-1675-4a73-8f51-31bc220a80bd)

**Versão 2.0:**
![image](https://github.com/ViniTamburu26/Projeto-de-Software/assets/144508430/da6efa83-6f60-45c6-ac2d-425ec8f9c55e)

***

# Diagrama de Classes de Projeto
![image](https://github.com/ViniTamburu26/Projeto-de-Software/assets/144508430/a43bc20c-ae15-498e-9071-47e642d6c514)


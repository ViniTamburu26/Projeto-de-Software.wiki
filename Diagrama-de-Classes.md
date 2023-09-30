# Diagrama de Classes
![image](https://github.com/ViniTamburu26/Projeto-de-Software/assets/144508430/ce57431a-1675-4a73-8f51-31bc220a80bd)








## Dicionário

***

**Individuo** 

-->Classe para representar um individuo em situação de vulnerabilidade
* _Id_Individuo_
* _Nome_
* _Idade_
* _Gênero_
* _NecessidadeEspecial_ ->  Qualquer necessidade ou condição especial do indivíduo, como restrições alimentares ou mobilidade reduzida.
* _SituaçãoDeVulnerabilidade_ ->  Uma descrição da situação de vulnerabilidade do indivíduo

***

**Assistente Social** 

--> Classe para representar o assistente social
* _Id_Assistente_
* _Nome_
* _Telefone_
* _Email_ 

***

**Instituição** 

--> Classe para representar uma instituição
* _Id_Instituicao_
* _Nome_
* _Endereco_
* _Telefone_
* _Email_
* _TipoDeInstituicao_ -> O tipo de instituição (ONG, governo, instituição de caridade, etc.)

***

**Solicitação**

 --> Classe para representar uma solicitação feita por um individuo, que pode ser atendida por um assistente social
* _Id_solicitacao_
* _Id_solicitante_
* _Id_assistente_
* _DataDeCriacao_
* _DataDeAtendimento_
* _Descricao_ -> Uma descrição detalhada da solicitação, incluindo quaisquer informações relevantes.
* _TipoDeAssistencia_ -> O tipo específico de assistência solicitada (alimentação, abrigo, assistência médica, etc.).
* _RecursosNecessarios_
* _Estado_ -> O estado atual da solicitação (pendente, em andamento, concluída, etc.).

***

**Serviço**

 -->Classe para representar um serviço ofertado por uma instituição afiliada

* _IdServico_
* _Nome_
* _Descricao_ -> Uma descrição detalhada do serviço, incluindo o que ele oferece e como é prestado.
* _Categoria_ -> Categorias ou tipos de serviços às quais o serviço pertence (alimentação, abrigo, assistência médica, auxilio psicológico, etc.).
* _Custo_
* _Responsavel_ -> Instituição que oferta o serviço

***

**Ponto de Apoio** 

-->Classe para representar um ponto de apoio gerenciado por uma instituição afiliada
* _Id_
* _Endereco_
* _InfoDeContato_ 
* _HorarioDeFuncionamento_
* _Capacidade_
* _Funcionalidade_ --> Serviços e recursos disponíveis no ponto de apoio


***

**Relatorio De Individuo** 

-->Classe para representar um relatório de um individuo específico, que pode ser gerado por um assistente social
* _Id_Relatorio_
* _DataGeracao_
* _Individuo_ --> Objeto da classe indivíduo que contém as informações relevantes do indivíduo
* _AssistenteResponsavel_ --> O nome ou identificação do assistente social que criou o relatório.
* _HistoricoDeAssistencia_ --> Um histórico das assistências anteriores fornecidas ao indivíduo.
* _NecessidadesERequisitos_ --> As necessidades específicas do indivíduo e os requisitos para assistência futura.
* _Obs_ --> Qualquer informação adicional relevante ou observações feitas pelo assistente social.

***

**Evento**

--> Classe para representar um evento beneficente organizado por uma instituição
* _Id_Evento_
* _Nome_
* _Data_
* _Hora_
* _Descricao_ --> Uma descrição detalhada do evento, incluindo seus objetivos e propósito.
* _Localizacao_
* _Responsavel_ --> Instituição responsável pela organização do evento

***





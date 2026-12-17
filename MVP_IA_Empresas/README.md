# Como as empresas brasileiras se comportam em relação à IA

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Wq9IwZ1oUZe2FfGdjPZmwpj4ep97wx7c?usp=sharing)

## Crescimento da adoção, aplicações no trabalho e barreiras à implementação

Projeto acadêmico descritivo com os microdados públicos da TIC Empresas 2025 e tabelas oficiais das edições 2024 e 2025, do Cetic.br/NIC.br.

## Situação

O notebook está adaptado ao template oficial fornecida pela IES PUC Rio.

## Perguntas analisadas na pesquisa 

A escolha do tema surgiu do interesse em entender como as empresas brasileiras estão incorporando a inteligência artificial às suas atividades. A expansão dessas ferramentas também traz dúvidas sobre como orientar seu uso, preparar os profissionais e avaliar suas possibilidades e limitações.

O projeto busca abrir um debate sobre essas questões a partir dos dados da pesquisa TIC Empresas, considerando as seguintes perguntas:

 1. Como a proporção de empresas que utilizam IA mudou entre 2024 e 2025?
 2. Como a adoção varia conforme o porte e o setor de atividade em 2025?
 3. Em quais atividades as empresas utilizam IA?
 4. Quais dificuldades são relatadas pelas empresas que não utilizam essas tecnologias?

A análise tem caráter exploratório e descritivo, sem treinamento de modelos ou avaliação de relações causais. O objetivo é organizar evidências sobre a adoção, as aplicações e as barreiras ao uso de IA nas empresas pesquisadas, contribuindo para a discussão sobre orientação, capacitação e uso responsável dessas tecnologias.

## Estrutura

- [MVP_IA_Empresas_Template.ipynb](MVP_IA_Empresas_Template.ipynb) é o notebook principal, com código, tabelas e cinco figuras que você poderá visualizar.
- [Rascunhos_Revisao_MVP_IA_Empresas.md](Rascunhos_Revisao_MVP_IA_Empresas.md) reúne as evidências e os textos usados na revisão.
- `dados/` guarda cópias extraídas dos microdados e das tabelas oficiais.
- `documentacao/` reúne fontes, questionário, metodologia e dicionário público.
- `saidas_template/` reúne os arquivos analíticos, as tabelas, as figuras e os registros de execução exportados.
- `requirements.txt` fixa as versões das bibliotecas de análise.
- `historico/` guarda o backup, o roteiro técnico, as versões anteriores e seus resultados. A pasta é local e está no `.gitignore`.

## Como executar

Google Colab
Abra `MVP_IA_Empresas_Template.ipynb` no Google Colab, salve uma cópia editável e execute todas as células em ordem.

VS Code
Baixe o projeto pelo GitHub em Code → Download ZIP, extraia os arquivos e abra a pasta no VS Code. É necessário ter Python instalado e as extensões Python e Jupyter habilitadas.

No terminal da pasta do projeto, instale as dependências:
python -m pip install -r requirements.txt ipykernel

Abra MVP_IA_Empresas_Template.ipynb, selecione o ambiente Python em que instalou as dependências como kernel e execute todas as células em ordem.

Dados e resultados
A execução exige acesso à Internet. As entradas atuais são três URLs públicas da fonte. O notebook baixa e verifica os pacotes, registra as versões das bibliotecas e cria a pasta saidas_template/ com os resultados.


## Metodologia

O recorte mantém 31 colunas de uma base pública com 4.171 registros e 327 colunas. A base original é preservada. Códigos 97, 98 e 99 das perguntas detalhadas tornam-se ausentes na cópia analítica, com auditoria das razões originais. O indicador H9_AGREG fornecido pela fonte é preservado.

Os percentuais principais seguem os denominadores de divulgação: total de empresas para adoção, usuárias para aplicações e não usuárias para barreiras. As contagens de entrevistas são apresentadas sem peso. A alternativa condicionada às respostas válidas é mostrada separadamente: ela não responde à mesma pergunta que o percentual sobre o grupo de divulgação. A ausência de menção não prova ausência de barreira.

Para comparar 2024 e 2025, usei os resultados das tabelas oficiais, sem considerar que as mesmas empresas participaram nos dois anos. Analisei o porte e o setor separadamente, mantendo os seis grupos de atividade da base pública. Os dados não permitem calcular quanto cada trabalhador passou a produzir, quanto as empresas lucraram com a IA ou quanto gastam para mantê-la.

## Fontes 

Núcleo de Informação e Coordenação do Ponto BR (NIC.br). TIC Empresas 2025: microdados com controle estatístico de confidencialidade, dicionário e tabelas, versão 1.0. https://cetic.br/pt/pesquisa/empresas/microdados/

Núcleo de Informação e Coordenação do Ponto BR (NIC.br). TIC Empresas 2024: tabelas oficiais, versão 1.0. https://cetic.br/pt/arquivos/pesquisa/2024/empresas/

Os dados e a documentação são disponibilizados sob licença CC BY 4.0, com atribuição ao NIC.br/Cetic.br. A coleta da edição de 2025 foi realizada pela instituição por meio de entrevistas telefônicas, entre fevereiro de 2025 e janeiro de 2026. Neste projeto, foram utilizados os dados públicos já disponibilizados para análise.



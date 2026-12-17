# Como as empresas brasileiras se comportam em relação à IA

## Crescimento da adoção, aplicações no trabalho e barreiras à implementação

Projeto acadêmico descritivo com os microdados públicos da TIC Empresas 2025 e tabelas oficiais das edições 2024 e 2025, do Cetic.br/NIC.br.

## Situação

O notebook está adaptado ao template oficial e contém as interpretações, respostas e conclusão para revisão da autora. Ainda faltam a revisão autoral, a declaração final de contribuições, o preenchimento dos dados de entrega e a publicação e execução final no Colab.

## Perguntas

1. Como a proporção de empresas usuárias de IA mudou entre 2024 e 2025?
2. Como a adoção varia por porte e setor em 2025?
3. Quais aplicações de IA aparecem nas atividades empresariais?
4. Quais barreiras são registradas nas respostas das empresas não usuárias?

O objetivo é exploratório e descritivo, sem treinamento de modelos ou inferência causal.

## Estrutura

- [MVP_IA_Empresas_Template.ipynb](MVP_IA_Empresas_Template.ipynb) é o notebook principal, com código, tabelas e cinco figuras.
- [Rascunhos_Revisao_MVP_IA_Empresas.md](Rascunhos_Revisao_MVP_IA_Empresas.md) reúne as evidências e os textos usados na revisão.
- `dados/` guarda cópias extraídas dos microdados e das tabelas oficiais.
- `documentacao/` reúne fontes, questionário, metodologia e dicionário público.
- `saidas_template/` reúne os arquivos analíticos, as tabelas, as figuras e os registros de execução exportados.
- `requirements.txt` fixa as versões das bibliotecas de análise.
- `historico/` guarda o backup, o roteiro técnico, as versões anteriores e seus resultados. A pasta é local e está no `.gitignore`.

## Como executar

Abra `MVP_IA_Empresas_Template.ipynb` no Google Colab, salve uma cópia editável e execute todas as células em ordem. As entradas atuais são três URLs públicas da fonte. O notebook baixa e verifica os pacotes e cria `saidas_template/` no diretório da execução.

Para a publicação da disciplina, baixe os três ZIPs originais listados em C02, preserve os bytes e publique os pacotes em `dados/`. Depois atualize as três entradas de `FONTES` com as URLs raw correspondentes. Os hashes esperados estão no notebook e em [documentacao/fontes.md](documentacao/fontes.md). O notebook registra as versões das bibliotecas em cada execução.

## Metodologia

O recorte mantém 31 colunas de uma base pública com 4.171 registros e 327 colunas. A base original é preservada. Códigos 97, 98 e 99 das perguntas detalhadas tornam-se ausentes na cópia analítica, com auditoria das razões originais. O indicador H9_AGREG fornecido pela fonte é preservado.

Os percentuais principais seguem os denominadores de divulgação: total de empresas para adoção, usuárias para aplicações e não usuárias para barreiras. As contagens de entrevistas são apresentadas sem peso. A alternativa condicionada às respostas válidas é mostrada separadamente: ela não responde à mesma pergunta que o percentual sobre o grupo de divulgação. A ausência de menção não prova ausência de barreira.

A comparação temporal utiliza as tabelas oficiais, sem tratar edições como um painel das mesmas empresas. Porte e setor são analisados separadamente; os seis grupos de atividade do arquivo público são mantidos. Não há estimação de produtividade individual, lucro atribuível à IA ou custo monetário de manutenção.

## Fontes e licença dos dados

Núcleo de Informação e Coordenação do Ponto BR (NIC.br). TIC Empresas 2025: microdados com controle estatístico de confidencialidade, dicionário e tabelas, versão 1.0. https://cetic.br/pt/pesquisa/empresas/microdados/

Núcleo de Informação e Coordenação do Ponto BR (NIC.br). TIC Empresas 2024: tabelas oficiais, versão 1.0. https://cetic.br/pt/arquivos/pesquisa/2024/empresas/

Os dados e a documentação são disponibilizados sob CC BY 4.0, conforme os metadados da fonte. Manter atribuição e respeitar a licença dos arquivos de origem. A coleta da pesquisa não foi realizada pela autora deste projeto.

## Limites da versão

O apoio técnico e as contribuições autorais devem ser consolidados na declaração final do notebook. As interpretações incluídas precisam da revisão da autora. Para a entrega, execute a versão revisada em uma sessão nova do Colab e confira os requisitos e permissões.


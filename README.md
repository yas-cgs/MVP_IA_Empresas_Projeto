# Como as empresas brasileiras se comportam em relação à IA

Projeto acadêmico da PUC-Rio sobre adoção, aplicações e barreiras ao uso de inteligência artificial nas empresas brasileiras. A análise usa os microdados públicos da TIC Empresas 2025 e as tabelas oficiais de 2024 e 2025, do Cetic.br/NIC.br. O notebook segue o template oficial da disciplina.

[Abrir o notebook do MVP](MVP_IA_Empresas/MVP_IA_Empresas_Simplificado.ipynb) · [Consultar as tabelas e as quatro figuras](MVP_IA_Empresas/saidas_simplificado/)

## Perguntas da pesquisa

1. Como a proporção de empresas que utilizam IA mudou entre 2024 e 2025?
2. Como a adoção varia conforme o porte e o setor de atividade em 2025?
3. Em quais atividades as empresas utilizam IA?
4. Quais dificuldades são relatadas pelas empresas que não utilizam essas tecnologias?

## Como executar

**Google Colab.** Abra o notebook simplificado, salve uma cópia editável e execute todas as células em ordem.

**VS Code.** Abra a pasta `MVP_IA_Empresas` com as extensões Python e Jupyter instaladas. No terminal dessa pasta, instale as dependências. Abra o notebook, selecione o mesmo ambiente Python como kernel e execute todas as células em ordem.

```bash
python -m pip install -r requirements.txt ipykernel
```

O notebook precisa de internet para baixar e verificar os três pacotes públicos. A execução registra as versões das bibliotecas e salva os resultados em `saidas_simplificado/`.

## Metodologia

O recorte usa 31 das 327 colunas da base pública, com 4.171 registros. A análise preserva a base original e trata os códigos 97, 98 e 99 como ausências na cópia analítica dos itens detalhados. O indicador agregado `H9_AGREG` é mantido.

Os percentuais principais usam os pesos da pesquisa. A adoção considera todas as empresas, as aplicações consideram as usuárias e as barreiras consideram as não usuárias. A proporção entre respostas válidas usa uma base diferente. As contagens de entrevistas são apresentadas sem peso.

A comparação entre 2024 e 2025 usa os indicadores oficiais de cada edição. Porte e setor são analisados separadamente. O trabalho é exploratório e descritivo, sem treinamento de modelos nem avaliação de efeitos causais.

## Dados e documentação

- [`dados/`](MVP_IA_Empresas/dados/) contém cópias extraídas dos microdados e das tabelas oficiais.
- [`documentacao/`](MVP_IA_Empresas/documentacao/) reúne o questionário, a metodologia e o dicionário público. O [registro de fontes](MVP_IA_Empresas/documentacao/fontes.md) lista as referências e os hashes esperados dos pacotes.
- [`requirements.txt`](MVP_IA_Empresas/requirements.txt) fixa as versões das bibliotecas de análise.

Os dados e a documentação são disponibilizados sob licença CC BY 4.0, com atribuição ao NIC.br/Cetic.br. [Microdados TIC Empresas 2025](https://cetic.br/pt/pesquisa/empresas/microdados/) · [Tabelas TIC Empresas 2024](https://cetic.br/pt/arquivos/pesquisa/2024/empresas/)

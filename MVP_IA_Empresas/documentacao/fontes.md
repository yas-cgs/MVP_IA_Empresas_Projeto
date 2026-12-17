# Fontes, licença e integridade

Origem: Núcleo de Informação e Coordenação do Ponto BR (NIC.br), Centro Regional de Estudos para o Desenvolvimento da Sociedade da Informação (Cetic.br).

- TIC Empresas 2025, microdados com controle estatístico de confidencialidade, dicionário e tabelas, versão 1.0: https://cetic.br/pt/pesquisa/empresas/microdados/
- TIC Empresas 2024, tabelas oficiais, versão 1.0: https://cetic.br/pt/arquivos/pesquisa/2024/empresas/
- Questionário 2025: https://cetic.br/media/microdados/1040/tic_empresas_2025_questionario_v1.0.pdf
- Metodologia 2025: https://cetic.br/media/microdados/1084/tic_empresas_2025_relatorio_metodologico_v1.0.pdf

Obtenção desta cópia: 17/12/2026. Dados e documentação: CC BY 4.0, conforme os metadados de origem. A autoria da coleta é do NIC.br/Cetic.br. A pasta `dados/` contém cópias extraídas. O notebook usa os ZIPs baixados das URLs de C02 e confere os hashes antes de processar os dados.

## Arquivos de entrada e SHA-256

Os caminhos abaixo indicam onde guardar os ZIPs originais para a publicação. Os ZIPs ainda precisam ser baixados.

- `dados/oficial_tabelas_2024.zip`: `7e49870288a0a9c4a2988da952ae8e9ce9cbafbf398fd83c1386424d71bfde66`
- `dados/oficial_tabelas_2025.zip`: `09a8c1290734b7d57f8a1d4fd304d6b0d96edbe006ec00aa087b9024bb1da086`
- `dados/publico_2025.zip`: `578cbe2df0f607753dc27e185360866dbb4f73776d3a49d597ac94eeb59fad16`

## Notas de mensuração

O arquivo público tem 4.171 registros e 327 colunas, com seis agrupamentos de mercados. O recorte analítico usa 31 colunas. Não se recupera detalhamento suprimido por confidencialidade.

As tabelas oficiais de proporções de 2024 e 2025 são lidas das abas H9. H10 e H13 de 2025 servem para a checagem dos resultados dos microdados com os denominadores de divulgação. A comparação temporal utiliza indicadores agregados; não há painel de empresas identificadas.

Os registros de aplicação de H13 e dos tipos H9 divergem em 11 entrevistas do arquivo público. A causa individual não é conhecida; o código preserva os dados, apresenta a auditoria e não inventa respostas para compatibilizá-los.

As planilhas podem ter mais casas decimais que a apresentação na página de indicadores. O notebook mantém a precisão da planilha nas contas, arredondando apenas a exibição.

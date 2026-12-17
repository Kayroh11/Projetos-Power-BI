# Projetos Power BI

Projetos de Power BI desenvolvidos durante meus estudos de análise de dados, com foco em transformar dados brutos em dashboards claros e úteis para a tomada de decisão.

## Ferramentas e técnicas

- Power BI Desktop
- Power Query (tratamento e normalização de dados)
- Medidas DAX
- Segmentação de dados interativa
- Visualização de dados (cartões, gráficos de barras e colunas)

---

## Projeto 1 — Dashboard de análise de vendas

Dashboard de faturamento construído a partir da base de dados disponibilizada pela Hashtag Treinamentos. O objetivo foi sair do visual básico do tutorial e criar uma visão mais completa e legível para quem não tem conhecimento técnico.

### Principais insights

- Faturamento total de **64,17 milhões** no período analisado (jun/2021 a ago/2023).
- A marca **Contoso** lidera o faturamento, seguida por Litware e Proseware.
- Apenas dois produtos concentram a maior parte das vendas: a **Telephoto Conversion Lens X400 Prata (43,25%)** e o **DVD M360 Preto (21,95%)** — juntos, cerca de 65% do faturamento, um sinal de forte concentração em poucos itens.
- O pico mensal de faturamento ocorreu em **novembro de 2021**.

### Tratamento dos dados

Após importar a base, realizei o tratamento no Power Query: normalização para unir as colunas que representavam o nome dos clientes e renomeação de colunas para deixar o significado de cada campo mais claro.

### Visual inicial

Esse era o visual ensinado no tutorial:

<img width="895" height="497" alt="Visual inicial do dashboard" src="https://github.com/user-attachments/assets/5e7e168b-98a0-4215-98b1-d33fe6dc2a59" />

A partir dele, trabalhei formas de extrair mais informação da tabela e deixar o dashboard mais legível.

### Melhoria 1 — Top 10 produtos por faturamento

Implementei um gráfico com os 10 produtos que mais contribuíram para o faturamento da empresa. Essa visão ajuda em decisões de compra, investimento e planejamento de campanhas voltadas ao aumento do lucro. Pesquisei como construir o visual e fiz a implementação.

### Melhoria 2 — Segmentação com botões

No tutorial, a segmentação por país era feita com checkboxes, o que prejudicava a harmonia visual e a usabilidade. Troquei por botões, incluindo a opção **"Selecionar tudo"**: assim, o usuário não corre o risco de visualizar apenas uma faixa dos dados sem perceber, e o botão também serve para limpar a seleção.

### Melhoria 3 — Identidade visual

Criei uma logo para uma empresa fictícia (H Hashtag), reposicionei o cartão de faturamento geral e ajustei cores de gráficos e textos para um visual mais apresentável e harmônico. Como é uma análise de faturamento simples, sem comparação entre períodos, uma única cor nos gráficos foi suficiente.

### Melhoria 4 — Medidas DAX

Implementei medidas DAX para que os cálculos sejam feitos automaticamente, respeitando os filtros selecionados. A medida em uso no dashboard é a de **Faturamento**; outras foram criadas como treinamento.

### Resultado final

<img width="1309" height="769" alt="Resultado final do dashboard" src="https://github.com/user-attachments/assets/f1bd65ed-1f8e-45eb-9580-64f0451a1f4f" />

### Como abrir

Baixe o arquivo `.pbix` deste repositório e abra no Power BI Desktop (gratuito).

---

*Primeiro dashboard que construí — um resultado satisfatório para o início dos estudos, e a base para os próximos projetos.*

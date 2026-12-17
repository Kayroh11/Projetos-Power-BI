• Projetos Power BI
 Aqui se encontram meus projetos iniciais em Power BI.


## Projeto 1 - Dashboard de análise de vendas ##

- Após importar a base de dados disponibilizada pela Hashtag Treinamentos, realizei um tratamento básico de dados através do Power Query, normalização pra unir as colunas que representavam o nome dos clientes, alteração do nome de colunas pra representar melhor o que elas significavam.
- Pude aprender a criar gráficos de cartões, gráficos de barras e colunas.
- Aprendi a criar segmentação de dados, implementando botões pra que os dados fossem filtrados por país.


Esse era o visual inicial, do que foi ensinado por eles:

  <img width="895" height="497" alt="Screenshot 2026-12-17 183006_edited" src="https://github.com/user-attachments/assets/5e7e168b-98a0-4215-98b1-d33fe6dc2a59" />

É um gráfico bem simples, então a partir disso comecei a trabalhar formas de extrair mais dados da tabela, trabalhar com visuais e deixar a informação mais legível, visto que a intenção com o Dashboard é transmitir as informações de forma legível pra quem talvez não tenha um conhecimento tão técnico. 

Melhora 1: Mais um gráfico.

- Pensei em implementar um gráfico que mostrasse o top 10 dos produtos que mais contribuíram pro faturamento da empresa, o que ajudaria nas tomadas de decisão na hora de comprar, investir ou planejar campanhas buscando o aumento do lucro. Pesquisei por informações de como faria e executei essa implementação.

Melhora 2: Decisão por uma segmentação com botões.

- No tutorial inicial, a ideia era que a seleção da segmentação fosse através de "checkboxes", o que atrapalhava tanto na harmonia do Dashboard quanto na modernização da forma de filtrar os dados. Sendo assim, optei por alterar a segmentação pra botões, incluindo a opção de selecionar tudo pois notei que o usuário poderia filtrar dados sem perceber e visualizar apenas uma faixa dos dados, o botão de Selecionar tudo também serviria pra limpar a seleção.

Melhora 3: Implementação e melhoria visual do Dashboard.

- Utilizando as funções do próprio Power BI, criei uma logo pra uma empresa fictícia chamada de H Hashtag, levei o gráfico de cartão que mostrava o faturamento geral pro canto direito e mantive a logo do lado esquerdo.
- Realizei a alteração das cores dos gráficos e dos textos presentes de forma a deixar o Dashboard mais apresentável e harmônico. Por ser uma análise de faturamento simples, gráficos com uma cor só bastava, já que outros períodos não seriam comparados dessa vez.

Melhoria 4: Com meu processo de aprendizado avançando, implementei medidas DAX pra que os cálculos pra exibição dos dados fossem feitos de forma automática respeitando os filtros selecionados. No momento a medida DAX sendo utilizada é a de Faturamento, porém criei outras como treinamento, que não serão usadas nesse momento.

Resultado final:

<img width="1309" height="769" alt="AdobeExpressPhotos_0add9e7397b34668a756480b545dc6e9_CopyEdited" src="https://github.com/user-attachments/assets/f1bd65ed-1f8e-45eb-9580-64f0451a1f4f" />


Comentários: Considerando que esse foi meu primeiro Dashboard, acredito que esse foi um resultado satisfatório.


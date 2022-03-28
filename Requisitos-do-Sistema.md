<pre><code>
1. Cada membro do grupo gera uma lista sucinta dos requisitos.
2. O grupo se reúne para consolidar os requisitos iniciais.
3. O grupo prioriza a lista de requisitos.
A lista de requisitos deve ter as seguintes colunas:

• Número do requisito
• Descrição
• Classificação (RF: Requisito Funcional; RNF: Requisito Não Funcional)
• Dependências (Números de outros requisitos, os quais o requisito é dependente)
• Esforço (Para desenvolver: Alto; Médio; Baixo)
• Relevância (Para o negócio: Alta; Média; Baixa)
• Risco (Para o projeto: Alto; Médio; Baixo)
Ordene a tabela pela prioridade do requisito.

</code></pre>


***

> [**Layout de Formatação]:** _Número do requisito. Descrição `Classificação` `Dependências`  `Esforço`  `Relevância` `Risco`_
 
1. Lista do Vitu
<table>
 <tr>
  <th>Número do requisito</th>
  <th>Descrição</th>
  <th>Classificação</th>
  <th>Dependências</th>
  <th>Esforço</th>
  <th>Relevância</th>
  <th>Risco</th>
 </tr>

 <tr>
  <td>1</td>
  <td>Definir Enredo</td>
  <td>RNF</td>
  <td>Jogabilidade, IdentidadeVisual, TrilhaSonora, MudançasHistória</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>2</td>
  <td>Planejar Como a jogabilidade será codada</td>
  <td>RF</td>
  <td>DefinirEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>3</td>
  <td>Programação Harmoniosa, bem estruturada e otimizada</td>
  <td>RF</td>
  <td>DefinirEnredo, Jogabilidade</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>4</td>
  <td>Desenvolver uma identidade visual própria e única para o jogo</td>
  <td>RNF</td>
  <td>DefinirEnredo, TrilhaSonora</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>5</td>
  <td>Desenvolver a trilha e ambientação Sonora</td>
  <td>RNF</td>
  <td>DefinirEnredo, IdentidadeVisual</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>6</td>
  <td>Traçar as mecanicas de mudanças na história baseado na tomada de decisão do player</td>
  <td>RF</td>
  <td>Definir Enredo, Jogabilidade, IdentidadeVisual, TrilhaSonora</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>7</td>
  <td>Estruturar uma boa campanha de marketing para o recebimento do jogo</td>
  <td>RNF</td>
  <td></td>
  <td>Baixo</td>
  <td>Alta</td>
  <td>Baixo</td>
 </tr>
</table>


Lista Do Kenny: 
<table>
 <tr>
  <th>Número do requisito</th>
  <th>Descrição</th>
  <th>Classificação</th>
  <th>Dependências</th>
  <th>Esforço</th>
  <th>Relevância</th>
  <th>Risco</th>
 </tr>

 <tr>
  <td>1</td>
  <td>Determinar Enredo</td>
  <td>RNF</td>
  <td></td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>2</td>
  <td>Codificação dos personagens e dos cenários</td>
  <td>RF</td>
  <td>DeterminarEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>3</td>
  <td>Design de personagens e cenários</td>
  <td>RNF</td>
  <td>DeterminarEnredo, codificação</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>4</td>
  <td>Jogabilidade única</td>
  <td>RF</td>
  <td>DeterminarEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>5</td>
  <td>Músicas e efeitos sonoros sincronizados com o enredo</td>
  <td>RNF</td>
  <td>DefinirEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>6</td>
  <td>Mudanças de enredo de acordo com as escolhas do jogador</td>
  <td>RF</td>
  <td>Determinar Enredo</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>7</td>
  <td>Possibilitar teorias pós jogo</td>
  <td>RNF</td>
  <td>Determinar Enredo</td>
  <td>Baixo</td>
  <td>Médio</td>
  <td>Médio</td>
 </tr>

<tr>
  <td>8</td>
  <td>Uma boa campanha de marketing</td>
  <td>RNF</td>
  <td>Determinar Enredo</td>
  <td>Baixo</td>
  <td>Alta</td>
  <td>Baixo</td>
 </tr>

<tr>
  <td>9</td>
  <td>O jogo poder interagir com a interface do computador</td>
  <td>RF</td>
  <td>Determinar Enredo, Jogabilidade</td>
  <td>Alto</td>
  <td>Médio</td>
  <td>Alto</td>
 </tr>
</table>


Lista Do Gui:
<table>
 <tr>
  <th>Número do requisito</th>
  <th>Descrição</th>
  <th>Classificação</th>
  <th>Dependências</th>
  <th>Esforço</th>
  <th>Relevância</th>
  <th>Risco</th>
 </tr>

 <tr>
  <td>1</td>
  <td>Escrever o enredo</td>
  <td>RNF</td>
  <td></td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>2</td>
  <td>Projetar o design dos personagens e do ambiente</td>
  <td>RNF</td>
  <td>EncreverEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>3</td>
  <td>Criar uma trilha sonora</td>
  <td>RNF</td>
  <td>Escrever Enredo, Design</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>4</td>
  <td>Estruturar o sistema de equipamentos</td>
  <td>RF</td>
  <td>DefinirEnredo, Desing</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>5</td>
  <td>Projetar o sistemas de intens de cura e de mana</td>
  <td>RF</td>
  <td>DefinirEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>6</td>
  <td>Emplementar o sistema das ramificações da historia</td>
  <td>RF</td>
  <td>DefinirEnredo</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>7</td>
  <td>Estruturar as diferente mecanicas de combate</td>
  <td>RF</td>
  <td>Definirenredo</td>
  <td>Alta</td>
  <td>Alta</td>
  <td>Alta</td>
 </tr>

<tr>
  <td>8</td>
  <td>Garantir que o enredo seja cativante</td>
  <td>RNF</td>
  <td>Defunirenredo</td>
  <td>Alta</td>
  <td>Alta</td>
  <td>Médio</td>
 </tr>

<tr>
  <td>9</td>
  <td>Fazer com que as batalhas contra os chefes sejam unicas</td>
  <td>RF</td>
  <td>Defunirenredo, Desing, Trilhasonora</td>
  <td>Alto</td>
  <td>Médio</td>
  <td>Médio</td>
 </tr>

<tr>
  <td>10</td>
  <td>pensar numa forma do jogo ter um alto indice de visualisações</td>
  <td>RnF</td>
  <td>Defunirenredo, Desing, Trilhasonora</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>
</table>


***

* 2/ 3 -> Junção Das Ideias Iniciais e Consolidação Dos requisitos
<table>
 <tr>
  <th>Número do requisito</th>
  <th>Descrição</th>
  <th>Classificação</th>
  <th>Dependências</th>
  <th>Esforço</th>
  <th>Relevância</th>
  <th>Risco</th>
 </tr>

 <tr>
  <td>1</td>
  <td>Definir Enredo/ Desenvolve-lô de forma cativante</td>
  <td>RNF</td>
  <td>Jogabilidade, IdentidadeVisual, TrilhaSonora, MudançasHistória</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>2</td>
  <td>Planejar Como a jogabilidade será codada (cura/mana/sistema de combate)</td>
  <td>RF</td>
  <td>DefinirEnredo</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>3</td>
  <td>Programação Harmoniosa, bem estruturada e otimizada</td>
  <td>RF</td>
  <td>DefinirEnredo, Jogabilidade</td>
  <td>Alto</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>4</td>
  <td>Desenvolver uma identidade visual própria e única para o jogo (tendo em vista o enredo como base, traços visuais/ personalidades)</td>
  <td>RNF</td>
  <td>DefinirEnredo, TrilhaSonora</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>5</td>
  <td>Desenvolver a trilha e ambientação Sonora</td>
  <td>RNF</td>
  <td>DefinirEnredo, IdentidadeVisual</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Médio</td>
 </tr>

 <tr>
  <td>6</td>
  <td>Traçar as mecanicas de sistema das ramificações da historia</td>
  <td>RF</td>
  <td>Definir Enredo, Jogabilidade, IdentidadeVisual, TrilhaSonora</td>
  <td>Médio</td>
  <td>Alto</td>
  <td>Alto</td>
 </tr>

 <tr>
  <td>7</td>
  <td>Estruturar uma boa campanha de marketing para o recebimento do jogo</td>
  <td>RNF</td>
  <td></td>
  <td>Baixo</td>
  <td>Alta</td>
  <td>Baixo</td>
 </tr>

<tr>
  <td>8</td>
  <td>Possibilitar Teorias Pós Jogo (extendendo a vida útil por meio de teorização por parte dos fãs)</td>
  <td>RNF</td>
  <td>DeterminarEnredo, História, Jogabilidade</td>
  <td>Baixo</td>
  <td>Médio</td>
  <td>Médio</td>
 </tr>
</table>


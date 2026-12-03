<a id="topo"></a>

<p align="center"><img src="../assets/banner-6-heuristicas-ux.png" alt="Banner — Heurísticas e UX" width="100%"></p>

# Heurísticas e UX — Camp Food

<a id="menu"></a>

<p align="center">
  <a href="#61-metodologia-de-avaliação">Metodologia</a> &nbsp;·&nbsp;
  <a href="#62-usabilidade-comunicabilidade-e-coerência-visual">Usabilidade e comunicabilidade</a> &nbsp;·&nbsp;
  <a href="#63-heurísticas-de-nielsen">Heurísticas de Nielsen</a> &nbsp;·&nbsp;
  <a href="#64-acessibilidade">Acessibilidade</a> &nbsp;·&nbsp;
  <a href="#65-signos-metalinguísticos">Signos metalinguísticos</a>
</p>

---

<p>Análise das telas do aplicativo com base em critérios de usabilidade, experiência do usuário (UX), comunicabilidade e acessibilidade, identificando como a interface facilita a navegação, a compreensão das informações, a interação e o acesso dos usuários às funcionalidades do sistema.</p>

---

## 6.1 Metodologia de avaliação

<p>A avaliação foi conduzida por meio de inspeção analítica das interfaces projetadas para o <b>Camp Food</b>, fundamentada em três pilares da área de Interação Humano-Computador (IHC):</p>

<ul>
  <li><b>Avaliação Heurística (Jakob Nielsen):</b> verificação de conformidade das telas de onboarding e navegação principal com as 10 heurísticas de usabilidade.</li>
  <li><b>Engenharia Semiótica (Clarisse de Souza):</b> análise da comunicabilidade, observando como os signos estáticos, dinâmicos e metalinguísticos transmitem a intenção do designer ao usuário.</li>
  <li><b>Diretrizes de Acessibilidade (WCAG):</b> inspeção de contraste cromático, redimensionamento tipográfico, áreas de toque e suporte a tecnologias assistivas.</li>
</ul>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.2 Usabilidade, comunicabilidade e coerência visual

### 6.2.1 Usabilidade (eficiência, controle e prevenção de erros)

<ul>
  <li><b>Navegação e controle do usuário:</b> as telas internas têm o botão de retorno (<code>&lt;</code>) no cabeçalho, à esquerda, e uma barra de navegação inferior com 4 ícones (Início, Busca, Configurações e Notificações), o que favorece a orientação e a liberdade de navegação.</li>
  <li><b>Reconhecimento em vez de memorização:</b> na tela inicial (<i>Explorar</i>), a barra de busca com lupa, o banner promocional e as categorias ilustradas (Bebidas, Salgados, Doces) permitem encontrar itens rapidamente, sem precisar lembrar nomes de lojas.</li>
  <li><b>Contraste e legibilidade (ponto de atenção):</b> textos secundários em cinza claro sobre cards cinza-azulados (como “Conte como foi a sua experiência”, “Ótimo atendimento!” e “Hambúrguer, sanduíches e hot-dogs”) têm contraste baixo, o que dificulta a leitura rápida. <i>Melhoria indicada:</i> usar <code>#1F2A3D</code> ou <code>#395886</code> nesses textos, que passam no nível AA (ver <a href="2-paleta-tipografia.md#contrastes-testados">contrastes testados</a>).</li>
</ul>

### 6.2.2 Comunicabilidade (Engenharia Semiótica)

<ul>
  <li><b>Clareza na proposta de cada tela:</b> os títulos diretos (“Avaliações”, “Olá! O que vamos pedir hoje?”, “Vendedores do Campus”) e os cards de lojas, com logotipo, nome e local de entrega (“Retirada no hall”), comunicam o que cada área oferece e como funciona a logística no campus.</li>
  <li><b>Redução de ambiguidade na busca:</b> o contador de resultados (“3 opções encontradas”) informa imediatamente o retorno da consulta, evitando dúvidas sobre o funcionamento do filtro.</li>
</ul>

### 6.2.3 Coerência visual (consistência e padrões)

<ul>
  <li><b>Paleta e fundo:</b> fundo azul-claro suave (<code>#F0F3FA</code> / <code>#D5DEEF</code>) em todas as telas, criando uma identidade calma e padronizada com o fluxo de onboarding.</li>
  <li><b>Tipografia e cabeçalhos:</b> títulos em azul-marinho (<code>#395886</code>), com peso semibold/bold, alinhados à esquerda ao lado da seta (<code>&lt;</code>), mantendo a mesma hierarquia nas três telas.</li>
  <li><b>Geometria dos componentes:</b> cantos arredondados nos cards de

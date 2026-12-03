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

Avaliação das telas do **Camp Food** sob os critérios de usabilidade, experiência do usuário (UX), comunicabilidade e acessibilidade, identificando pontos fortes da interface e oportunidades de melhoria na interação.

---

## 6.1 Metodologia de avaliação

A avaliação foi conduzida por meio de inspeção analítica das interfaces projetadas para o aplicativo, fundamentada em três pilares da área de Interação Humano-Computador (IHC):

- **Avaliação Heurística (Jakob Nielsen):** verificação de conformidade das telas de onboarding e navegação principal com as 10 heurísticas de usabilidade.
- **Engenharia Semiótica (Clarisse de Souza):** análise da comunicabilidade, observando como os signos estáticos, dinâmicos e metalinguísticos transmitem a intenção do designer ao usuário.
- **Diretrizes de Acessibilidade (WCAG):** inspeção de contraste cromático, redimensionamento tipográfico, áreas de toque e suporte a tecnologias assistivas.

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.2 Usabilidade, comunicabilidade e coerência visual

### 6.2.1 Usabilidade (eficiência, controle e legibilidade)

- **Navegação e controle do usuário:** as telas internas contam com botão de retorno (`<`) no canto superior esquerdo e barra de navegação inferior fixa com 4 destinos (*Início*, *Busca*, *Configurações* e *Notificações*), facilitando a orientação e a reversão de ações.
- **Reconhecimento em vez de memorização:** na tela inicial (*Explorar*), a barra de busca com lupa, o banner promocional e os atalhos visuais de categoria (*Bebidas*, *Salgados*, *Doces*) permitem localizar produtos sem exigir que o usuário memorize nomes de lojas.
- **Contraste e legibilidade (ponto de melhoria):** textos secundários em cinza claro aplicados sobre cards cinza-azulados (como *"Conte como foi a sua experiência"*, *"Ótimo atendimento!"* e *"Hambúrguer, sanduíches e hot-dogs"*) apresentam baixo contraste, dificultando a leitura rápida.
  - **Recomendação:** substituir a cor desses textos por `#1F2A3D` ou `#395886`, garantindo conformidade com o nível AA da WCAG (ver [contrastes testados](2-paleta-tipografia.md#contrastes-testados)).

### 6.2.2 Comunicabilidade (Engenharia Semiótica)

- **Clareza na proposta de cada tela:** cabeçalhos objetivos (*"Avaliações"*, *"Olá! O que vamos pedir hoje?"*, *"Vendedores do Campus"*) e cards informativos com logotipo, nome da loja e ponto de entrega (*"Retirada no hall"*) deixam explícito o propósito de cada área e a logística de retirada no ambiente universitário.
- **Redução de ambiguidade na busca:** o contador de resultados (*"3 opções encontradas"*) informa imediatamente o retorno da consulta, evitando que o usuário tenha dúvidas se a filtragem funcionou.

### 6.2.3 Coerência visual (consistência e padrões)

- **Paleta e atmosfera:** o fundo azul-claro suave (`#D5DEEF` / `#F0F3FA`) mantém unidade visual desde o onboarding até as telas internas.
- **Hierarquia tipográfica:** títulos em azul-marinho (`#395886`) com peso semibold/bold, alinhados à esquerda ao lado do ícone de voltar (`<`), preservam o mesmo padrão estrutural nas três telas.
- **Geometria dos componentes:** cantos arredondados consistentes nos cards de lojas, botões de categoria e campos de entrada.

<p align="center">
  <img width="100%" alt="Telas B01 a B03: explorar, busca e avaliações" src="https://github.com/user-attachments/assets/8daa24e0-d917-4d70-935e-2c401500a934"><br>
  <sub><em>Figura 1: Telas B01 a B03 (Explorar, Busca e Avaliações)</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.3 Heurísticas de Nielsen

A tabela abaixo sintetiza a aplicação das **10 heurísticas de Nielsen** nas telas de onboarding e navegação do Camp Food, destacando evidências na interface e oportunidades de evolução:

| # | Heurística | Manifestação na interface / Ponto de atenção |
|---|---|---|
| **1** | **Visibilidade do estado do sistema** | Indicadores de paginação (quatro pontos abaixo do texto) destacam em azul-escuro a etapa atual do onboarding; seletores ativos na acessibilidade mudam de cor ao serem marcados. |
| **2** | **Compatibilidade entre o sistema e o mundo real** | Linguagem cotidiana e próxima do contexto universitário (*"Comida boa pertinho de você!"*, *"Compre ou venda no Campus"*), acompanhada de ícones familiares de comidas e gestos manuais. |
| **3** | **Controle e liberdade do usuário** | Botão *"Pular"* no topo da tela 01 permite sair do tutorial a qualquer momento, e a seta de retorno (`<`) nas telas seguintes permite revisar passos anteriores. |
| **4** | **Consistência e padrões** | Estrutura padronizada em todo o fluxo: ilustração superior, título centralizado em negrito, texto de apoio, paginação e botão principal arredondado fixo na base (*"Começar"*, *"Próximo"*, *"Iniciar"*). |
| **5** | **Prevenção de erros** | *Ponto de atenção:* nos formulários de cadastro e avaliação, recomenda-se desabilitar o botão de envio ou exibir validação em tempo real enquanto campos obrigatórios estiverem vazios. |
| **6** | **Reconhecimento em vez de memorização** | Categorias ilustradas (*Bebidas*, *Salgados*, *Doces*) e pré-visualização imediata do tamanho da fonte (*"Exemplo: Brownie R$ 6,00"*) evitam que o usuário precise adivinhar o resultado de suas escolhas. |
| **7** | **Flexibilidade e eficiência de uso** | Usuários recorrentes podem pular o onboarding na primeira tela e acessar diretamente a busca rápida na tela inicial; atalhos de categoria agilizam a filtragem de itens. |
| **8** | **Design estético e minimalista** | Cada tela do onboarding concentra uma única mensagem central, com frases curtas e respiro visual adequado entre os componentes. |
| **9** | **Ajudar usuários a reconhecer, diagnosticar e recuperar-se de erros** | *Ponto de atenção:* incluir mensagens claras em vermelho/alerta abaixo dos campos de login e busca (ex.: *"Nenhum vendedor encontrado para este termo"*) para orientar a correção. |
| **10** | **Ajuda e documentação** | A tela 03 (*"Como Interagir"*) atua como guia rápido integrado, instruindo sobre os gestos básicos de navegação e apresentando o acesso às configurações de acessibilidade. |

<p align="center">
  <img width="100%" alt="Telas 01 a 04 do onboarding do Camp Food" src="https://github.com/user-attachments/assets/f34023f0-d917-45ba-bfa7-a5b74605479a"><br>
  <sub><em>Figura 2: Onboarding, telas 01 a 04</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.4 Acessibilidade

### 6.4.1 Recursos implementados no Camp Food

- **Ajuste de tipografia com feedback em tempo real:** os botões `A-` (diminuir) e `A+` (aumentar) alteram dinamicamente o campo de amostra (*"Exemplo: Brownie R$ 6,00"*), permitindo validar o conforto de leitura antes de concluir.
- **Alternância de contraste (Normal / Alto contraste):** seletor dedicado com estado ativo visível. Na tela *A04*, o modo de alto contraste aplica fundo escuro (`#000000` / azul profundo), tipografia branca e destaques em amarelo vibrante e azul saturado.
- **Compatibilidade com leitor de tela:** seção informativa dedicada esclarece o suporte a leitores nativos do dispositivo e garante que as imagens possuem descrições textuais alternativas (`alt`).
- **Áreas de toque acessíveis:** botões amplos e bem espaçados (`A-`, `A+`, *"Normal"*, *"Alto contraste"*, *"Concluir"* e *"Continuar"*) reduzem erros de toque em telas móveis.
- **Feedback redundante de conclusão:** na tela *Acessibilidade 02*, o ícone circular verde com sinal de verificação (`✓`) acompanha o título *"Acessibilidade Configurada"* e o texto *"Tudo pronto! Pode continuar a aproveitar o Camp Food"*, comunicando o estado por cor, forma e texto simultaneamente.

<p align="center">
  <img width="100%" alt="Telas de configuração de acessibilidade: tamanho da fonte, contraste e leitor de tela" src="https://github.com/user-attachments/assets/a6ad610f-cf73-4c8d-af2c-b5443af0880c"><br>
  <sub><em>Figura 3: Telas de acessibilidade</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.5 Signos metalinguísticos

Na perspectiva da Engenharia Semiótica, os signos metalinguísticos são elementos inseridos pelo designer para explicar como interagir com a interface e quais respostas esperar do sistema.

### Ícones e símbolos orientadores

- **Gesto manual com seta curva (Onboarding 03):** comunica visualmente a possibilidade de tocar para ver detalhes e deslizar horizontalmente para avançar entre telas.
- **Controles `A-` e `A+` (Acessibilidade):** simbolizam de forma universal a redução e a ampliação da escala tipográfica.
- **Ícone de confirmação em verde (Acessibilidade 02):** sinaliza o encerramento bem-sucedido da configuração antes do retorno ao fluxo principal.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img width="100%" alt="Tela 03 do onboarding, Como interagir, com o gesto de deslizar" src="https://github.com/user-attachments/assets/dc46f8a1-d917-42fb-bd23-455f206ac0cb"><br>
      <sub><em>Figura 4: Onboarding 03, com o gesto de deslizar</em></sub>
    </td>
    <td align="center" width="50%">
      <img width="100%" alt="Tela de acessibilidade com botões A- e A+" src="https://github.com/user-attachments/assets/5f624f17-f704-490a-ac48-d80f206ac0cb"><br>
      <sub><em>Figura 5: Tela de acessibilidade, com A- e A+</em></sub>
    </td>
  </tr>
</table>

### Textos instrucionais e *placeholders*

- **Dicas de interação:** frases como *"Toque pra ver detalhes, deslize para avançar"* e *"Visualize os vendedores cadastrados no Camp Food"* explicam diretamente o comportamento esperado em cada tela.
- **Preenchimento guiado (*placeholders*):** os textos internos *"Buscar comidas..."* e *"Conte como foi a sua experiência"* orientam o formato e o conteúdo da entrada de dados antes da digitação.

<p align="center">
  <img width="80%" alt="Telas de Avaliações e de Explorar com vendedores" src="https://github.com/user-attachments/assets/bf810d15-ff4e-4856-aff7-3ee1eef68d5a"><br>
  <sub><em>Figura 6: Telas de Avaliações e de Explorar/Vendedores</em></sub>
</p>

---

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a> &nbsp;·&nbsp; <a href="../README.md">← Voltar ao README</a></p>

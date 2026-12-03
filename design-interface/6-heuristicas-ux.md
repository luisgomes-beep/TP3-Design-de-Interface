<a id="topo"></a>

<p align="center"><img src="../assets/banner-6-heuristicas-ux.png" alt="Banner — Heurísticas e UX" width="100%"></p>

# Heurísticas e UX — Camp Food

<a id="menu"></a>

<div align="center">

[Metodologia](#61-metodologia-de-construção) · [Usabilidade e comunicabilidade](#62-usabilidade-comunicabilidade-e-coerência-visual) · [Heurísticas de Nielsen](#63-heurísticas-de-nielsen) · [Acessibilidade](#64-acessibilidade) · [Signos metalinguísticos](#65-signos-metalinguísticos)

</div>

---

<div align="justify">

Análise das telas do aplicativo com base em critérios de usabilidade, experiência do usuário (UX), comunicabilidade e acessibilidade, identificando como a interface facilita a navegação, a compreensão das informações, a interação e o acesso dos usuários às funcionalidades do sistema.

</div>

---

## 6.1 Metodologia de construção

<div align="justify">

A análise foi construída com base nos conhecimentos adquiridos nos documentos da disciplina de Interação Humano-Computador (IHC). Foram usados os conceitos de heurísticas de UX, usabilidade, comunicabilidade e acessibilidade para avaliar as telas do Camp Food. A partir deles, foram identificados e analisados os elementos presentes na interface, considerando seus critérios, suas funcionalidades e a forma como contribuem para a experiência e a interação dos usuários.

</div>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.2 Usabilidade, comunicabilidade e coerência visual

### 6.2.1 Usabilidade (eficiência, controle e prevenção de erros)

- **Navegação e controle do usuário:** as telas internas têm o botão de retorno (<) no cabeçalho, à esquerda, e uma barra de navegação inferior com 4 ícones (Início, Busca, Configurações e Notificações), o que favorece a orientação e a liberdade de navegação.
- **Reconhecimento em vez de memorização:** na tela central, a barra de busca com lupa, o banner promocional e as categorias ilustradas (Bebidas, Salgados, Doces) permitem encontrar itens rapidamente, sem precisar lembrar nomes de lojas.
- **Contraste e legibilidade (ponto de atenção):** textos secundários em cinza claro sobre cards cinza-azulados (como “Conte como foi a sua experiência”, “Ótimo atendimento!” e “Hambúrguer, sanduíches e hot-dogs”) têm contraste baixo, o que dificulta a leitura rápida. *Melhoria indicada:* usar `#1F2A3D` ou `#395886` nesses textos, que passam no nível AA (ver [contrastes testados](2-paleta-tipografia.md#contrastes-testados)).

### 6.2.2 Comunicabilidade (Engenharia Semiótica)

- **Signos estáticos claros:** os títulos diretos (“Avaliações”, “Olá! O que vamos pedir hoje?”, “Vendedores do Campus”) e os cards de lojas, com logotipo, nome e local de entrega (“Retirada no hall”), comunicam o que cada área oferece e como funciona a logística no campus.
- **Signos metalinguísticos (instruções e dicas):**
  - O placeholder “Buscar comidas...” na barra de pesquisa e “Conte como foi a sua experiência” no campo de comentário orientam o usuário sobre o dado esperado em cada entrada.
  - O subtítulo “Visualize os vendedores cadastrados no Camp Food” e o contador “3 opções encontradas” explicam o escopo e o resultado da listagem.

### 6.2.3 Coerência visual (consistência e padrões)

- **Paleta e fundo:** fundo azul-claro suave em todas as telas, criando uma identidade calma e padronizada com o fluxo de onboarding.
- **Tipografia e cabeçalhos:** títulos em azul-marinho, com peso semibold/bold, alinhados à esquerda ao lado da seta (<), mantendo a mesma hierarquia nas três telas.
- **Geometria dos componentes:** cantos arredondados nos cards de listagem, nos botões de categoria e na barra de busca.

<p align="center">
  <img width="100%" alt="Onboarding B01 a B03: telas de explorar, busca e avaliações" src="https://github.com/user-attachments/assets/8daa24e0-0809-4d70-935e-2c401500a934"><br>
  <sub><em>Figura 1: Telas B01 a B03 (Explorar, Busca e Avaliações)</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.3 Heurísticas de Nielsen

### 6.3.1 Heurísticas aplicadas no onboarding

| Heurística | Onde se manifesta |
|---|---|
| **1 · Visibilidade do estado do sistema** | Indicadores de progresso (quatro pontos abaixo do texto) destacam em azul escuro a tela atual, mostrando em qual etapa do onboarding o usuário está. |
| **2 · Compatibilidade com o mundo real** | Linguagem cotidiana e próxima do contexto universitário (“Comida boa pertinho de você!”, “Compre ou venda no Campus”, “Salgados, Doces e Bebidas”), com ilustrações familiares (personagens cozinheiros e gesto manual). |
| **3 · Controle e liberdade do usuário** | Opção “Pular” no topo da tela 01 e seta de retorno (<) nas telas 02, 03 e 04 para voltar às etapas anteriores. |
| **4 · Consistência e padrões** | Mesma estrutura em todas as telas: ilustração no alto, título centralizado em negrito, texto explicativo, indicador de paginação e botão de ação arredondado fixo na base (“Começar”, “Próximo”, “Iniciar”). |
| **8 · Design estético e minimalista** | Uma mensagem principal por tela, com textos curtos e bastante espaço livre ao redor dos elementos. |
| **10 · Ajuda e documentação** | A tela 03 (“Como Interagir”) funciona como guia rápido inicial: ensina os gestos básicos e apresenta o menu de acessibilidade. |

<p align="center">
  <img width="100%" alt="Telas 01 a 04 do onboarding do Camp Food" src="https://github.com/user-attachments/assets/f34023f0-d917-45ba-bfa7-a5b74605479a"><br>
  <sub><em>Figura 2: Onboarding, telas 01 a 04</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.4 Acessibilidade

### 6.4.1 Configurações de acessibilidade do Camp Food

- **Ajuste de tamanho de fonte com pré-visualização imediata:** botões A- (diminuir) e A+ (aumentar) e um campo de amostra em tempo real (“Exemplo: Brownie R$ 6,00”) permitem regular a legibilidade conforme a necessidade visual.
- **Modo de contraste (Normal / Alto contraste):** seletor explícito com os botões “Normal” e “Alto contraste”. Na tela A04, o alto contraste aplica fundo escuro (preto ou azul muito escuro), textos principais em branco e destaques em amarelo vibrante e azul saturado, e indica visualmente qual opção está selecionada.
- **Leitor de tela e texto alternativo:** seção informativa (“Leitor de tela”) avisa que o aplicativo é compatível com o leitor do aparelho e que “as imagens trazem descrição em texto”.
- **Tamanho e espaçamento das áreas de toque:** botões largos, altos e bem espaçados (A-, A+, “Normal”, “Alto contraste”, “Concluir” e “Continuar”) facilitam o acionamento preciso.
- **Feedback de conclusão (visual e textual):** na tela Acessibilidade 02, o ícone circular verde com check acompanha “Acessibilidade Configurada” e “Tudo pronto! Pode continuar a aproveitar o Camp Food”, confirmando o sucesso de forma redundante (cor, ícone e texto).

<p align="center">
  <img width="100%" alt="Telas de configuração de acessibilidade: tamanho da fonte, contraste e leitor de tela" src="https://github.com/user-attachments/assets/a6ad610f-cf73-4c8d-af2c-b5443af0880c"><br>
  <sub><em>Figura 3: Telas de acessibilidade</em></sub>
</p>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## 6.5 Signos metalinguísticos

Nas telas do Camp Food, os signos metalinguísticos orientam o uso e comunicam estados da interface por meio de elementos visuais e textuais.

### Ícones e símbolos que explicam ações

O gesto manual com seta curva (onboarding 03) instrui como tocar e deslizar; os botões A- e A+ indicam diminuir e aumentar a fonte; e o círculo verde com check (Acessibilidade 02) confirma a conclusão da configuração.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img width="100%" alt="Tela 03 do onboarding, Como interagir, com o gesto de deslizar" src="https://github.com/user-attachments/assets/dc46f8a1-9d40-42fb-bd23-455f24a7330e"><br>
      <sub><em>Figura 4: Onboarding 03, com o gesto de deslizar</em></sub>
    </td>
    <td align="center" width="50%">
      <img width="100%" alt="Tela de acessibilidade com botões A- e A+" src="https://github.com/user-attachments/assets/5f624f17-f704-490a-ac48-d80f206ac0cb"><br>
      <sub><em>Figura 5: Tela de acessibilidade, com A- e A+</em></sub>
    </td>
  </tr>
</table>

### Textos instrucionais e placeholders

Frases explicativas (“Toque pra ver detalhes, deslize para avançar”, “O Camp Food é compatível com o leitor de tela...”, “Visualize os vendedores cadastrados...”) e dicas dentro dos campos (“Buscar comidas...”, “Conte como foi a sua experiência”, “Exemplo: Brownie R$ 6,00”) ensinam como interagir com cada recurso. As Figuras 4 e 5 também ilustram esses textos.

<p align="center">
  <img width="80%" alt="Telas de Avaliações e de Explorar com vendedores" src="https://github.com/user-attachments/assets/bf810d15-ff4e-4856-aff7-3ee1eef68d5a"><br>
  <sub><em>Figura 6: Telas de Avaliações e de Explorar/Vendedores</em></sub>
</p>

---

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a> &nbsp;·&nbsp; <a href="../README.md">← Voltar ao README</a></p>

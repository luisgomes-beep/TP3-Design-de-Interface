<a id="topo"></a>

<p align="center"><img src="../assets/banner-6-heuristicas-ux.png" alt="Banner — Heurísticas e UX" width="100%"></p>

# Heurísticas e UX
Consiste na análise das telas do aplicativo com base em critérios de usabilidade, experiência do usuário (UX), comunicabilidade e acessibilidade, identificando como a interface facilita a navegação, a compreensão das informações, a interação e o acesso dos usuários às funcionalidades do sistema.


<a id="menu"></a>


# 6. heuristicas-ux/ telas e explicação dos critérios

## 6.1 Metodologia de construção

A construção da análise foi realizada com base nos conhecimentos adquiridos por meio dos documentos disponibilizados na disciplina de Interação Humano-Computador (IHC). Foram utilizados os conceitos de heurísticas de UX, usabilidade, comunicabilidade e acessibilidade para avaliar as telas do aplicativo Camp Food. A partir desses conhecimentos, foram identificados e analisados os elementos presentes na interface, considerando seus critérios, funcionalidades e a forma como contribuem para a experiência e interação dos usuários com o aplicativo.





</div>

---

## 6.2 Usabilidade, comunicabilidade e coerência visual

### 6.2. 1. Usabilidade (Eficiência, Controle e Prevenção de Erros)

- Navegação e controle do usuário: Todas as telas possuem o botão de retorno (<) no cabeçalho superior esquerdo e uma barra de navegação inferior (bottom navigation) com 4 ícones (Início, Busca, Configurações e Notificações/Sino), favorecendo a orientação e a liberdade de navegação.

- Reconhecimento em vez de memorização: Na tela central, o uso de barra de busca com lupa, banner promocional visual e categorias ilustradas (Bebidas, Salgados, Doces) permite que o usuário encontre itens rapidamente sem precisar lembrar nomes de lojas.

- Contraste e legibilidade: Textos secundários em cinza claro sobre cards cinza-azulados (como "Conte como foi a sua experiência", "Ótimo atendimento!" e "Hambúrguer, sanduíches e hot-dogs") possuem baixo contraste, dificultando a leitura rápida.

### 6.2.2 Comunicabilidade (Engenharia Semiótica)

- Signos estáticos claros: Os títulos diretos ("Avaliações", "Olá! O que vamos pedir hoje?", "Vendedores do Campus"), os cards de lojas com logotipo, nome e local de entrega ("Retirada no hall") comunicam bem o que cada área oferece e como funciona a logística no campus.

- Signos metalinguísticos (instruções e dicas):
  
  - O placeholder "Buscar comidas..." na barra de pesquisa e "Conte como foi a sua experiência" no campo de comentário orientam o usuário sobre o tipo de dado esperado em cada entrada.
  - O subtítulo "Visualize os vendedores cadastrados no Camp Food" e o contador "3 opções encontradas" explicam o escopo e o resultado da listagem na tela da direita.


### 6.2.3. Coerência Visual (Consistência e Padrões de Interface)

- Paleta e fundo: Uso uniforme do fundo azul-claro suave em todas as telas, criando identidade visual calma e padronizada com o fluxo de onboarding.

- Tipografia e cabeçalhos: Títulos principais em azul-marinho escuro com peso semibold/bold alinhados à esquerda ao lado da seta (<), mantendo a mesma hierarquia tipográfica nas três telas.

- Geometria dos componentes: Padrão consistente de cantos arredondados nos cards de listagem, nos botões de categoria e na barra de busca.

<img width="1145" height="723" alt="Captura de tela 2026-12-03 093652" src="https://github.com/user-attachments/assets/8daa24e0-0809-4d70-935e-2c401500a934" />
<p align="center"><sub><b>Figura 1 </b> — Onboarding B01  a B03.</sub></p>



> 


---

## 6.3 Heurísticas de Nielsen

### 6.3.1. Heurísticas de Nielsen Aplicadas

- Heurística 1 – Visibilidade do estado do sistema: Uso dos indicadores de progresso (quatro pontos abaixo do texto) que destacam em azul escuro a tela atual, mostrando em qual etapa do onboarding o usuário está.

- Heurística 2 – Compatibilidade entre o sistema e o mundo real: Uso de linguagem cotidiana e próxima ao contexto universitário ("Comida boa pertinho de você!", "Compre ou venda no Campus", "Salgados, Doces e Bebidas"), acompanhada de ilustrações familiares (personagens cozinheiros e gesto manual).

- Heurística 3 – Controle e liberdade do usuário: Presença da opção "Pular" no topo da tela 01 e da seta de retorno (<) nas telas 02, 03 e 04 para voltar às etapas anteriores.

- Heurística 4 – Consistência e padrões: Padronização da estrutura visual em todas as telas, mantendo ilustração na parte superior, título centralizado em negrito, texto explicativo abaixo, indicador de paginação e botão de ação arredondado fixo na base ("Começar", "Próximo", "Iniciar").

- Heurística 8 – Design estético e minimalista: Apresentação de uma mensagem principal objetiva por tela, com textos curtos e amplo espaçamento livre ao redor dos elementos.

- Heurística 10 – Ajuda e documentação: Inclusão da tela 03 ("Como Interagir"), que funciona como um guia rápido inicial ensinando os gestos básicos de navegação e a existência do menu de acessibilidade.


<img width="1152" height="528" alt="Captura de tela 2026-12-03 081217" src="https://github.com/user-attachments/assets/f34023f0-d917-45ba-bfa7-a5b74605479a" />
<p align="center"><sub><b>Figura 2 </b> — Onboarding 01  a 04.</sub></p>




> 




---

## 6.4 Acessibilidade

### 6.4.1 Configurações de acessibilidade do CampFood:

- Ajuste de tamanho de fonte com pré-visualização imediata: Presença dos botões A- (diminuir fonte) e A+ (aumentar fonte), acompanhados de um campo de amostra em tempo real ("Exemplo: Brownie R$ 6,00"), permitindo que o usuário ajuste a legibilidade do texto conforme sua necessidade visual.

- Alternância de modo de contraste (Normal / Alto contraste): Disponibilização de seletor explícito com os botões "Normal" e "Alto contraste". Na tela A04, o modo alto contraste aplica fundo escuro (preto/azul muito escuro), textos principais em branco e destaques em amarelo vibrante e azul saturado, maximizando a razão de contraste e indicando visualmente qual opção está selecionada.

- Compatibilidade explícita com leitores de tela e texto alternativo: Seção informativa dedicada ("Leitor de tela") que comunica diretamente ao usuário que o aplicativo é compatível com o leitor de tela do aparelho e informa que as imagens possuem descrição em texto ("As imagens trazem descrição em texto").

- Tamanho e espaçamento das áreas de toque: Uso de botões largos, altos e bem espaçados entre si (como A-, A+, "Normal", "Alto contraste" e os botões inferiores "Concluir" e "Continuar"), facilitando o acionamento preciso na tela.

- Feedback claro de conclusão (visual e textual): Na tela Acessibilidade 02, o ícone circular verde com sinal de verificação (check) acompanha a mensagem textual "Acessibilidade Configurada" e "Tudo pronto! Pode continuar a aproveitar o Camp Food", confirmando de forma redundante (cor, ícone e texto) o sucesso da configuração.

<img width="1117" height="696" alt="Captura de tela 2026-12-03 094934" src="https://github.com/user-attachments/assets/a6ad610f-cf73-4c8d-af2c-b5443af0880c" />
<p align="center"><sub><b>Figura 3 </b> — Onboarding Acessibilidade.</sub></p>

> 


---

## 6.5 Signos metalinguísticos

Nas telas do Camp Food, os signos metalinguísticos orientam o uso e comunicam estados da interface através de elementos visuais e textuais:

- Ícones e símbolos que explicam ações: O gesto manual com seta curva (tela Onboarding 03) instrui como tocar e deslizar; os botões A- e A+ indicam a diminuição e o aumento da fonte; e o círculo verde com sinal de verificação (check na tela Acessibilidade 02) confirma a conclusão da configuração.


<p align="center"><sub><b> <img width="565" height="777" alt="Captura de tela 2026-12-03 100602" src="https://github.com/user-attachments/assets/dc46f8a1-9d40-42fb-bd23-455f24a7330e" />
<p align="center"><sub><b>Figura 4 </b> — Tela Onboarding 03.</sub></p>


<p align="center"><sub><b> <img width="408" height="742" alt="Captura de tela 2026-12-03 101235" src="https://github.com/user-attachments/assets/5f624f17-f704-490a-ac48-d80f206ac0cb" />
<p align="center"><sub><b>Figura 5 </b> — tela Acessibilidade.</sub></p>



  - Textos instrucionais e placeholders: Frases explicativas ("Toque pra ver detalhes, deslize para avançar", "O Camp Food é compatível com o leitor de tela...", "Visualize os vendedores cadastrados...") e dicas dentro dos campos ("Buscar comidas...", "Conte como foi a sua experiência", "Exemplo: Brownie R$ 6,00") ensinam como interagir com cada recurso.

<p align="center"><sub><b> <img width="565" height="777" alt="Captura de tela 2026-12-03 100602" src="https://github.com/user-attachments/assets/dc46f8a1-9d40-42fb-bd23-455f24a7330e" />
<p align="center"><sub><b>Figura 6 </b> — Tela Onboarding 03.</sub></p>

<p align="center"><sub><b> <img width="408" height="742" alt="Captura de tela 2026-12-03 101235" src="https://github.com/user-attachments/assets/5f624f17-f704-490a-ac48-d80f206ac0cb" />
<p align="center"><sub><b>Figura 7 </b> — tela Acessibilidade.</sub></p>

<p align="center"><sub><b>  <img width="747" height="750" alt="Captura de tela 2026-12-03 102328" src="https://github.com/user-attachments/assets/bf810d15-ff4e-4856-aff7-3ee1eef68d5a" />
<p align="center"><sub><b>Figura 8 </b> — tela: Avaliações e Tela : Explorar/vendedores.</sub></p>







> 

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>



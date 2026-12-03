<a id="topo"></a>

<p align="center"><img src="../assets/banner-5-microinteracoes.png" alt="Banner — Microinterações" width="100%"></p>

# Microinterações

<a id="menu"></a>

<div align="center">

[Microinterações](#microinterações-1) · [No protótipo](#microinterações-no-protótipo) · [Animações da marca](#animações-da-marca) · [Ferramentas](#ferramentas-usadas-e-por-quê)

</div>

---

## Microinterações

<div align="justify">

Microinterações são pequenas respostas visuais do aplicativo a uma situação, como piscar, aparecer ou deslizar. Elas mostram que o app está "vivo" e respondendo, o que apoia a heurística de Nielsen de **visibilidade do estado do sistema** (o usuário sempre percebe o que está acontecendo). As duas microanimações abaixo são os ícones do Camp Food em movimento.

</div>

### Ícone do app

<p align="center">
  <img src="../assets/animacoes/icone-app-animado.gif" alt="O robô do ícone do app pisca e as faíscas verdes acendem" width="25%"><br>
  <sub><em>Figura 1: Ícone do app animado (120 quadros, 4,0 s)</em></sub>
</p>

<div align="justify">

O robô pisca (os olhos sorridentes viram pontos e voltam) e as faíscas verdes acendem e apagam. Piscar é o movimento mais simples e mais humano: mostra vida sem tirar o foco do ícone.

</div>

### Ícone interior

<p align="center">
  <img src="../assets/animacoes/icone-interior-animado.gif" alt="O traço verde aparece e o robô surge devagar" width="35%"><br>
  <sub><em>Figura 2: Ícone interior animado (83 quadros, 4,7 s)</em></sub>
</p>

<div align="justify">

O traço verde aparece e o robô surge devagar, de transparente a visível, e fica sorrindo. A entrada suave combina com as telas internas, onde o ícone aparece muitas vezes e não pode chamar atenção demais.

</div>

---

## Microinterações no protótipo

<div align="justify">

Esta seção mostra as microinterações do protótipo do Camp Food no Figma, gravadas no modo de apresentação. Cada GIF mostra a tela inteira da gravação, com um toque (o círculo cinza indica onde o dedo toca) e a resposta do app. Os arquivos estão em [`assets/microinteracoes`](../assets/microinteracoes/).

</div>

| Nº | Microinteração | Perfil | Heurística de apoio |
| :-: | --- | :-: | --- |
| 01 | [Cadastro do comprador: aceitar os termos](#1-cadastro-do-comprador-aceitar-os-termos) | Comprador | Visibilidade do estado |
| 02 | [Criar conta e tela de sucesso](#2-criar-conta-e-tela-de-sucesso) | Comprador | Feedback |
| 03 | [Começar a navegar](#3-começar-a-navegar) | Comprador | Continuidade |
| 04 | [Confirmar pedido](#4-confirmar-pedido) | Comprador | Prevenção de erros |
| 05 | [Detalhes do produto: escolher retirada e pagamento](#5-detalhes-do-produto-escolher-retirada-e-pagamento) | Comprador | Reconhecimento |
| 06 | [Detalhes do produto: seleção e quantidade](#6-detalhes-do-produto-seleção-e-quantidade) | Comprador | Consistência |
| 07 | [Vendedor: ajustar a quantidade do cardápio](#7-vendedor-ajustar-a-quantidade-do-cardápio) | Vendedor | Visibilidade do estado |
| 08 | [Vendedor: marcar o que está disponível](#8-vendedor-marcar-o-que-está-disponível) | Vendedor | Visibilidade do estado |
| 09 | [Voltar do cadastro à escolha de perfil](#9-voltar-do-cadastro-à-escolha-de-perfil) | Ambos | Controle e liberdade |
| 10 | [Vendedor: ver e recusar um pedido](#10-vendedor-ver-e-recusar-um-pedido) | Vendedor | Feedback |

### 1. Cadastro do comprador: aceitar os termos

<p align="center">
  <img src="../assets/microinteracoes/01-cadastro-comprador-termos.gif" alt="Cadastro do comprador: aceitar os termos" width="80%"><br>
  <sub><em>Figura 3: Cadastro do comprador: aceitar os termos</em></sub>
</p>

<div align="justify">

Na tela *Cadastro comprador*, o toque na caixa de seleção dos termos de uso a marca na hora, com o ícone de confirmação preenchido em azul.

**Visibilidade do estado do sistema.** O usuário vê imediatamente que o aceite foi registrado, antes de tocar em *Criar minha conta*.

</div>

### 2. Criar conta e tela de sucesso

<p align="center">
  <img src="../assets/microinteracoes/02-conta-criada-comprador.gif" alt="Criar conta e tela de sucesso" width="80%"><br>
  <sub><em>Figura 4: Criar conta e tela de sucesso</em></sub>
</p>

<div align="justify">

Ao tocar em *Criar minha conta*, a tela de formulário é substituída por uma tela verde-clara com ícone de confirmação e a mensagem *Conta criada com sucesso!*. O botão *Começar a navegar* já aparece para o próximo passo.

**Feedback de ação concluída.** A cor verde, o ícone e o texto confirmam o resultado sem depender de um só elemento.

</div>

### 3. Começar a navegar

<p align="center">
  <img src="../assets/microinteracoes/03-comecar-a-navegar.gif" alt="Começar a navegar" width="80%"><br>
  <sub><em>Figura 5: Começar a navegar</em></sub>
</p>

<div align="justify">

O toque em *Começar a navegar* leva da tela de sucesso para a tela inicial do comprador (*Olá! O que vamos pedir hoje?*), com busca, banner, categorias e vendedores em destaque.

**Continuidade do fluxo.** Depois da confirmação, o caminho para a ação seguinte é um único botão.

</div>

### 4. Confirmar pedido

<p align="center">
  <img src="../assets/microinteracoes/04-confirmar-pedido.gif" alt="Confirmar pedido" width="80%"><br>
  <sub><em>Figura 6: Confirmar pedido</em></sub>
</p>

<div align="justify">

Ao adicionar o produto, abre uma janela *Confirmar pedido?* com o resumo (item e total). Tocar em *Confirmar* leva à tela *Pedido realizado!*, com o número do pedido, o estado *aguardando resposta* e os botões *Acompanhar pedido* e *Voltar para o início*.

**Prevenção de erros e controle do usuário.** O resumo antes do envio e o botão *Voltar e revisar* evitam pedidos enviados por engano; depois do envio, o estado do pedido fica visível.

</div>

### 5. Detalhes do produto: escolher retirada e pagamento

<p align="center">
  <img src="../assets/microinteracoes/05-detalhes-suco-selecao-de-opcoes.gif" alt="Detalhes do produto: escolher retirada e pagamento" width="80%"><br>
  <sub><em>Figura 7: Detalhes do produto: escolher retirada e pagamento</em></sub>
</p>

<div align="justify">

Nos detalhes do *Suco de Laranja*, cada toque marca uma opção de *Forma de retirada* (no hall ou entrega em ponto específico) e de *Forma de pagamento* (Pix, dinheiro ou cartão).

**Reconhecimento em vez de memorização.** As opções ficam todas visíveis, e a resposta ao toque mostra o que está selecionado.

</div>

### 6. Detalhes do produto: seleção e quantidade

<p align="center">
  <img src="../assets/microinteracoes/06-detalhes-xburguer-selecao-e-quantidade.gif" alt="Detalhes do produto: seleção e quantidade" width="80%"><br>
  <sub><em>Figura 8: Detalhes do produto: seleção e quantidade</em></sub>
</p>

<div align="justify">

Mesma interação aplicada a outro produto (*X-Burguer*), agora com o controle de quantidade com os botões de menos e de mais.

**Consistência e padronização.** Telas de produto diferentes reaproveitam os mesmos controles, então o usuário aprende uma vez só.

</div>

### 7. Vendedor: ajustar a quantidade do cardápio

<p align="center">
  <img src="../assets/microinteracoes/07-ajuste-de-quantidade-cardapio.gif" alt="Vendedor: ajustar a quantidade do cardápio" width="80%"><br>
  <sub><em>Figura 9: Vendedor: ajustar a quantidade do cardápio</em></sub>
</p>

<div align="justify">

Na tela *Gerencie seu cardápio*, os botões de menos e de mais mudam o número de unidades de cada produto (brownie, cupcake) e o valor se atualiza na hora. O botão *Alterar quantidade* confirma a mudança.

**Visibilidade do estado do sistema.** O número muda a cada toque, sem esperar um envio para o usuário ver o resultado.

</div>

### 8. Vendedor: marcar o que está disponível

<p align="center">
  <img src="../assets/microinteracoes/08-disponibilidade-interruptores.gif" alt="Vendedor: marcar o que está disponível" width="80%"><br>
  <sub><em>Figura 10: Vendedor: marcar o que está disponível</em></sub>
</p>

<div align="justify">

Na tela *Disponibilidade*, cada produto tem um interruptor que passa de desligado para ligado (azul) ao toque. O botão *Salvar alterações* conclui a atualização.

**Estado sempre visível.** O interruptor mostra o estado atual de cada produto sem precisar abrir outra tela.

</div>

### 9. Voltar do cadastro à escolha de perfil

<p align="center">
  <img src="../assets/microinteracoes/09-voltar-para-escolha-de-perfil.gif" alt="Voltar do cadastro à escolha de perfil" width="80%"><br>
  <sub><em>Figura 11: Voltar do cadastro à escolha de perfil</em></sub>
</p>

<div align="justify">

Ao tocar na seta de voltar no *Cadastro vendedor*, o app retorna à tela *Como você quer usar o Camp Food?*, com o mascote entrando em movimento no topo e as opções *Quero comprar* e *Quero vender*.

**Controle e liberdade do usuário.** É possível sair do cadastro e escolher outro perfil, e a animação do mascote reforça a identidade da marca.

</div>

### 10. Vendedor: ver e recusar um pedido

<p align="center">
  <img src="../assets/microinteracoes/10-recusar-pedido.gif" alt="Vendedor: ver e recusar um pedido" width="80%"><br>
  <sub><em>Figura 12: Vendedor: ver e recusar um pedido</em></sub>
</p>

<div align="justify">

Em *Solicitações*, o botão *Ver Detalhes do pedido* abre o resumo do pedido (cliente, itens e valores) com os botões *Aceitar pedido* e *Recusar*. Ao recusar, aparece a tela *Pedido recusado!*, com ícone vermelho e o botão *Voltar às solicitações*.

**Feedback claro e diferenciado.** O vermelho e o ícone de erro separam visualmente a recusa da confirmação (verde), e há um caminho de volta.

</div>

---

## Animações da marca

<div align="justify">

Além dos ícones, o Camp Food tem três animações maiores, para a logo e para a ilustração das páginas internas. Elas seguem a mesma regra das microinterações: aparecer, parar e, no máximo, piscar. O passo a passo de cada uma, com as imagens, está na [Parte 2 de Ícones e ilustrações](3-icones-ilustracoes.md#parte-2-animações).

</div>

| Animação | Quadros | Duração | Arquivo |
| --- | --- | --- | --- |
| Logo principal | 190 | 7,6 s | [logo-final-animada.gif](../assets/animacoes/logo-final-animada.gif) |
| Logo situacional | 173 | 9,1 s | [logo-situacional-animada.gif](../assets/animacoes/logo-situacional-animada.gif) |
| Ilustração interior | 138 | 5,5 s | [ilustracao-interior-animada.gif](../assets/animacoes/ilustracao-interior-animada.gif) |

---

## Ferramentas usadas e por quê

| Ferramenta | Onde foi usada | Por que foi escolhida |
| --- | --- | --- |
| **Anim GIF Studio** | Os dois ícones animados (app e interior) | Simples: junta quadros e define o tempo de cada um, o que basta para piscar e surgir |
| **Krita** | A logo principal, a logo situacional e a ilustração interior | Gratuito e com linha do tempo de animação, que permite desenhar quadro a quadro |
| **Figma (modo de apresentação)** | As microinterações do protótipo (seção acima) | O protótipo interativo já executa os toques e as transições entre telas, então a gravação mostra o comportamento real do app |
| **Gravação de tela e conversão em GIF** | Os 10 GIFs das microinterações do protótipo | A gravação de tela foi convertida em GIF, sem recorte, para abrir direto no GitHub |
| **GIF** (formato de imagem animada) | Todas as animações | Abre direto na página do GitHub, sem player de vídeo e sem precisar baixar nada |

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a> &nbsp;·&nbsp; <a href="../README.md">← Voltar ao README</a></p>

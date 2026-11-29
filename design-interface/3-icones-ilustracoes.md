<p align="center">
  <img src="/assets/icones/icones-hero.svg" alt="Sete ícones do Camp Food: início, busca, favoritos, notificações, configurações, pedidos e editar" width="100%">
</p>

# Ícones e ilustrações — Camp Food

**Poucos traços, sempre os mesmos significados: ícones que a gente entende sem ler**  
Interação Humano-Computador · Universidade Federal do Amazonas (UFAM)

[Estilo](#-estilo-dos-ícones) · [Catálogo](#-catálogo-de-ícones) · [Consistência](#-consistência-semântica) · [Comunicabilidade](#-comunicabilidade) · [Acessibilidade](#-acessibilidade) · [Ilustrações](#-ilustrações) · [Paleta de cores](paleta-de-cores.md) · [Voltar ao README](/README.md)

---

## ● Visão geral

Os ícones do Camp Food foram **redesenhados de forma genérica em SVG** a partir dos que aparecem nas telas do protótipo: são **26 ícones** que cobrem a navegação, as ações, os estados do sistema e o painel do vendedor. O estilo é de **linha**, o mesmo das bibliotecas sugeridas no enunciado (Material Symbols e Phosphor Icons), e todas as cores vêm da [paleta](paleta-de-cores.md): **Noite (`#1D3156`)** para o traço, **Mata** para sucesso, **Urucum** para erro e **Encontro** para opções ligadas e adicionar.

---

## ● Estilo dos ícones

<p align="center">
  <img src="/assets/icones/icones-anatomia.svg" alt="Sino desenhado sobre uma grade de 24 por 24, com margem de segurança e anotações do estilo" width="100%">
</p>

| Regra | Como é aplicada |
| --- | --- |
| **Linha, não preenchimento** | Ícones de ação são só contorno. O preenchimento é reservado a **estados**: favorito ativo, sucesso, erro e ajuda. |
| **Um traço só** | 2 px em todos, com pontas e cantos arredondados, como a logo e os cards. |
| **Uma cor** | Noite `#1D3156` por padrão. Mudam de cor apenas os ícones de estado, sempre com as cores da paleta: sucesso em Mata `#2E7D32`, erro em Urucum `#C62828` e opção ligada em Encontro `#628ECB`. |
| **Tamanho** | 24 dp visuais, dentro de uma área de toque de 48 × 48 dp. |
| **Ícone + texto** | Nas ações importantes o ícone vem junto de um rótulo, para ninguém ter que adivinhar. |

---

## ● Catálogo de ícones

### Navegação

| Ícone | Nome | Significado | Onde aparece |
| --- | --- | --- | --- |
| <img src="/assets/icones/home.svg" width="40" alt="home"> | **Início** | Voltar à tela principal | Barra inferior |
| <img src="/assets/icones/search.svg" width="40" alt="search"> | **Buscar** | Procurar produtos e vendedores | Barra inferior e campo de busca |
| <img src="/assets/icones/heart.svg" width="40" alt="heart"> | **Favoritos** (inativo) | Itens salvos para depois | Barra inferior |
| <img src="/assets/icones/heart-filled.svg" width="40" alt="heart-filled"> | **Favoritos** (ativo) | Preenchido indica seleção ativa | Barra inferior e “Meus favoritos” no Perfil |
| <img src="/assets/icones/bell.svg" width="40" alt="bell"> | **Notificações** | Avisos do aplicativo | Barra inferior e menu do Perfil |
| <img src="/assets/icones/settings.svg" width="40" alt="settings"> | **Configurações** | Ajustar o aplicativo | Barra inferior |
| <img src="/assets/icones/chevron-left.svg" width="40" alt="chevron-left"> | **Voltar** | Retornar à tela anterior | Cabeçalho das telas internas |
| <img src="/assets/icones/chevron-right.svg" width="40" alt="chevron-right"> | **Abrir** | O item leva a outra tela | Painel do vendedor |
| <img src="/assets/icones/arrow-right.svg" width="40" alt="arrow-right"> | **Seguir** | Entrar numa opção da lista | Menu do Perfil |

<p align="center">
  <img src="/assets/icones/icones-navegacao.svg" alt="Barra de navegação com cinco ícones e o item Favoritos ativo" width="70%">
</p>

### Ações

| Ícone | Nome | Significado | Onde aparece |
| --- | --- | --- | --- |
| <img src="/assets/icones/plus-circle.svg" width="40" alt="plus-circle"> | **Adicionar** | Incluir um novo item | Telas de lista e cadastro |
| <img src="/assets/icones/pencil.svg" width="40" alt="pencil"> | **Editar** | Alterar informações | “Editar perfil” |
| <img src="/assets/icones/cart.svg" width="40" alt="cart"> | **Pedidos** | Acompanhar compras | “Meus pedidos” no Perfil |
| <img src="/assets/icones/mail.svg" width="40" alt="mail"> | **E-mail** | Conta institucional do usuário | Topo do Perfil |
| <img src="/assets/icones/logout.svg" width="40" alt="logout"> | **Sair** | Encerrar a sessão | “Sair da conta” |
| <img src="/assets/icones/swipe.svg" width="40" alt="swipe"> | **Deslizar** | Gesto de deslizar na tela (mão com seta curva) | Tutorial inicial (onboarding) |
| <img src="/assets/icones/toggle-on.svg" width="40" alt="toggle-on"> | **Ligado** | Opção ativada | Configurações e notificações |
| <img src="/assets/icones/toggle-off.svg" width="40" alt="toggle-off"> | **Desligado** | Opção desativada | Configurações e notificações |
| <img src="/assets/icones/star.svg" width="40" alt="star"> | **Avaliar** | Destaque ou avaliação de um item | Cards de produto |

### Estados e feedback

| Ícone | Nome | Significado | Onde aparece |
| --- | --- | --- | --- |
| <img src="/assets/icones/check-circle.svg" width="40" alt="check-circle"> | **Sucesso** | Ação concluída, como um pedido confirmado | Mensagens de confirmação |
| <img src="/assets/icones/x-circle.svg" width="40" alt="x-circle"> | **Erro** | Falha ou cancelamento | Mensagens de erro |
| <img src="/assets/icones/help-circle.svg" width="40" alt="help-circle"> | **Ajuda** | Dúvidas e suporte | “Ajuda e suporte” no Perfil |
| <img src="/assets/icones/accessibility.svg" width="40" alt="accessibility"> | **Acessibilidade** | Recursos de acessibilidade | Menu do Perfil |

<p align="center">
  <img src="/assets/icones/icones-feedback.svg" alt="Quatro exemplos de feedback: pedido confirmado, erro de envio, notificações ativadas e ajuda" width="80%">
</p>

### Painel do vendedor

| Ícone | Nome | Significado | Onde aparece |
| --- | --- | --- | --- |
| <img src="/assets/icones/package-plus.svg" width="40" alt="package-plus"> | **Publicar novo produto** | Cadastrar um item à venda | Painel do vendedor |
| <img src="/assets/icones/pencil-line.svg" width="40" alt="pencil-line"> | **Gerenciar cardápio** | Editar itens e preços | Painel do vendedor |
| <img src="/assets/icones/bars.svg" width="40" alt="bars"> | **Atualizar disponibilidade** | Informar o que ainda há para vender | Painel do vendedor |
| <img src="/assets/icones/bag.svg" width="40" alt="bag"> | **Ver meus produtos** | Consultar o que já foi publicado | Painel do vendedor |

---

## ● Consistência semântica

Um ícone comunica **a mesma coisa em todas as telas**, e uma mesma ideia nunca é representada por dois ícones diferentes.

| Conceito | Ícone | Regra |
| --- | --- | --- |
| Favoritos | <img src="/assets/icones/heart.svg" width="40" alt="heart"> <img src="/assets/icones/heart-filled.svg" width="40" alt="heart-filled"> | Coração. Contorno = não salvo ou aba inativa, preenchido = salvo ou aba ativa. |
| Notificações | <img src="/assets/icones/bell.svg" width="40" alt="bell"> | Sino, na barra inferior e no menu do Perfil. |
| Editar | <img src="/assets/icones/pencil.svg" width="40" alt="pencil"> <img src="/assets/icones/pencil-line.svg" width="40" alt="pencil-line"> | Lápis, no Perfil e no cardápio. O traço embaixo indica uma edição de lista. |
| Avançar | <img src="/assets/icones/chevron-right.svg" width="40" alt="chevron-right"> <img src="/assets/icones/arrow-right.svg" width="40" alt="arrow-right"> | Seta ou chevron à direita: o item abre outra tela. |
| Produtos | <img src="/assets/icones/bag.svg" width="40" alt="bag"> <img src="/assets/icones/package-plus.svg" width="40" alt="package-plus"> | Sacola para ver produtos, caixa com “+” para publicar um novo. |
| Resultado de uma ação | <img src="/assets/icones/check-circle.svg" width="40" alt="check-circle"> <img src="/assets/icones/x-circle.svg" width="40" alt="x-circle"> | Sempre o mesmo par: check para sucesso, X para erro. |

---

## ● Comunicabilidade

Na **Engenharia Semiótica**, o designer conversa com o usuário por meio da interface. Os ícones são os signos dessa conversa.

| Tipo de signo | Exemplos | Como comunica |
| --- | --- | --- |
| **Icônico** (parece com o que representa) | <img src="/assets/icones/bell.svg" width="40" alt="bell"> <img src="/assets/icones/cart.svg" width="40" alt="cart"> <img src="/assets/icones/bag.svg" width="40" alt="bag"> <img src="/assets/icones/mail.svg" width="40" alt="mail"> <img src="/assets/icones/search.svg" width="40" alt="search"> | O usuário reconhece o objeto pela semelhança: sino é aviso, carrinho é pedido, sacola é produto. |
| **Convencional** (aprendido pelo uso) | <img src="/assets/icones/check-circle.svg" width="40" alt="check-circle"> <img src="/assets/icones/x-circle.svg" width="40" alt="x-circle"> <img src="/assets/icones/help-circle.svg" width="40" alt="help-circle"> <img src="/assets/icones/chevron-right.svg" width="40" alt="chevron-right"> | Check, X, interrogação e seta têm significado aprendido em outros aplicativos. |
| **Metalinguístico** (explica ou reforça a interface) | <img src="/assets/icones/check-circle.svg" width="40" alt="check-circle"> + “Pedido confirmado” | O ícone, a cor e o texto juntos dizem o que o sistema fez. |

**Intenções e feedbacks**

| O usuário quer… | Signo escolhido | Resposta do sistema |
| --- | --- | --- |
| Guardar um item para depois | <img src="/assets/icones/heart.svg" width="40" alt="heart"> | O coração passa de contorno para **preenchido**. |
| Ligar ou desligar uma opção | <img src="/assets/icones/toggle-off.svg" width="40" alt="toggle-off"> <img src="/assets/icones/toggle-on.svg" width="40" alt="toggle-on"> | A bolinha **desliza** para o lado e a trilha ganha cor. |
| Saber se o pedido deu certo | <img src="/assets/icones/check-circle.svg" width="40" alt="check-circle"> | Círculo **verde escuro** (Mata) com check e mensagem de texto. |
| Entender uma falha | <img src="/assets/icones/x-circle.svg" width="40" alt="x-circle"> | Círculo **vermelho** com X e texto explicando o que aconteceu. |
| Seguir para outra tela | <img src="/assets/icones/chevron-right.svg" width="40" alt="chevron-right"> | O chevron indica **navegação**; ao tocar, a tela muda. |
| Descobrir um gesto | <img src="/assets/icones/swipe.svg" width="40" alt="swipe"> | O tutorial inicial mostra o movimento antes de o usuário precisar dele. |

---

## ● Acessibilidade

| Combinação | Razão | Resultado |
| --- | --- | --- |
| Ícone Noite `#1D3156` sobre branco | 12,92:1 | AAA |
| Ícone Noite `#1D3156` sobre Névoa `#F0F3FA` | 11,63:1 | AAA |
| Check branco sobre Mata `#2E7D32` | 5,13:1 | AA |
| X branco sobre Urucum `#C62828` | 5,62:1 | AA |
| “+” branco sobre Encontro `#628ECB` | 3,36:1 | Passa para elementos gráficos (mínimo de 3:1) |

- **Área de toque** de pelo menos 48 × 48 dp, mesmo com o ícone de 24 dp.
- **Texto alternativo** para cada ícone usado sem rótulo (por exemplo, “Favoritos”, “Buscar”).
- **Nunca só a cor:** sucesso e erro sempre têm ícone e texto, para quem não distingue cores.

---

## ● Ilustrações

As ilustrações do app têm um papel diferente dos ícones: **dão personalidade e guiam escolhas**, e por isso são mais coloridas e com volume.

- **Mascote robô-chef:** é o rosto do Camp Food e aparece como ícone do aplicativo.
- **Sacola “Quero comprar” e barraca “Quero vender”:** as duas portas de entrada do app, uma para cada tipo de usuário.
- **Ícones 3D de bebida, salgado e doce:** representam as categorias de produtos.

Os ícones desta página são a versão genérica e simplificada dos usados nas telas. As ilustrações continuam como estão no protótipo do Figma.

---

## ● Referências

- [Material Symbols](https://fonts.google.com/icons)
- [Phosphor Icons](https://phosphoricons.com/)
- [Undraw](https://undraw.co/illustrations)

UFAM · 2026

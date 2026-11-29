<a id="topo"></a>

<p align="center">
  <img src="../assets/paleta/hero-interface.svg" alt="Sete pílulas de cor: #F0F3FA, #D5DEEF, #B1C9EF, #8AAEE0, #628ECB, #395886 e #9DBF8D" width="100%"><br>
  <sub><em>Figura 1: Paleta da interface, com seis azuis e um verde</em></sub>
</p>

# Paleta de cores e tipografia — Camp Food

**As cores e as letras que dão identidade ao Camp Food, e os motivos de cada escolha**  
Interação Humano-Computador · Universidade Federal do Amazonas (UFAM)

<a id="menu"></a>

<div align="center">

[Termos e siglas](#antes-de-começar-termos-e-siglas) · [Parte 1: Paleta](#parte-1-paleta-de-cores) · [Parte 2: Tipografia](#parte-2-tipografia) · [Motivos](#por-que-lobster-e-poppins-os-motivos) · [O que acompanha as fontes](#o-que-acompanha-as-fontes)

</div>

---

## Antes de começar: termos e siglas

<div align="justify">

Este documento usa vários termos técnicos de design e de acessibilidade. Eles estão explicados aqui, **antes** de aparecerem, para que a leitura fique tranquila. Se esbarrar em uma palavra desconhecida mais adiante, volte a esta tabela.

</div>

### Siglas e nomes do projeto

| Termo | O que significa |
| --- | --- |
| **UFAM** | Universidade Federal do Amazonas, a universidade onde o trabalho é feito. |
| **ICET** | Instituto de Ciências Exatas e Tecnologia, a unidade da UFAM onde fica o curso. |
| **IHC** | Interação Humano-Computador. É a área que estuda como as pessoas usam sistemas e como projetá-los para serem fáceis e agradáveis de usar. É o nome da disciplina. |
| **Camp Food** | O nome do aplicativo: uma plataforma para colegas do campus comprarem e venderem comida entre si. |
| **Figma** | Programa de design online usado para desenhar as telas do aplicativo e montar o protótipo (uma versão navegável, ainda sem programação). |
| **Interface** | Tudo o que a pessoa vê e toca no aplicativo: telas, botões, textos, cores e imagens. |
| **Heurísticas de Nielsen** | Lista de 10 regras gerais de usabilidade criada pelo pesquisador Jakob Nielsen. Servem como um “checklist” para avaliar se uma interface é boa de usar. |
| **Usabilidade** | O quanto o aplicativo é fácil, rápido e agradável de usar. |
| **Acessibilidade** | A capacidade de o aplicativo ser usado por o maior número possível de pessoas, incluindo quem tem baixa visão, daltonismo ou usa leitor de tela. |

### Termos sobre cor

| Termo | O que significa |
| --- | --- |
| **Paleta de cores** | O conjunto de cores escolhidas para o aplicativo. |
| **Cor primária (de identidade)** | A cor principal da marca, a que as pessoas associam ao aplicativo. |
| **Cor secundária** | Cores de apoio, que completam a primária sem competir com ela. |
| **Cor de acento** | Uma cor usada com moderação para chamar atenção a algo específico (por exemplo, a etiqueta “Novo”). |
| **Fundo e superfície** | Fundo é a cor atrás de tudo na tela. Superfície é a cor de blocos que ficam sobre o fundo, como cards e campos de texto. |
| **Estado** | A situação em que algo está: sucesso, erro, selecionado. As cores ajudam a comunicar o estado. |
| **Código hexadecimal (hex)** | A forma de escrever uma cor com 6 letras e números depois de um `#`, como `#395886`. Os 2 primeiros caracteres controlam o vermelho, os 2 do meio o verde e os 2 últimos o azul. |
| **RGB** | Sigla de Red, Green, Blue (vermelho, verde e azul em inglês). É a mesma cor escrita com 3 números de 0 a 255, como `57, 88, 134`. |
| **Contraste** | A diferença de claridade entre duas cores, geralmente o texto e o fundo. Quanto maior, mais fácil de ler. |
| **Razão de contraste** | O contraste medido em número, de `1:1` (cores iguais, não se lê nada) até `21:1` (preto sobre branco, o máximo). |
| **Daltonismo** | Dificuldade de distinguir certas cores, principalmente vermelho e verde. Por isso nenhuma informação deve depender só da cor. |
| **Psicologia das cores** | Estudo de como as cores costumam provocar sensações (por exemplo, o azul passa calma e confiança). |

### Termos sobre acessibilidade e contraste

| Termo | O que significa |
| --- | --- |
| **WCAG** | Web Content Accessibility Guidelines, em português “Diretrizes de Acessibilidade para Conteúdo Web”. É o padrão mundial de acessibilidade, publicado pela organização W3C. É a referência dos números de contraste deste documento. |
| **Nível AA** | O nível mínimo recomendado pela WCAG: razão de **4,5:1** para texto normal e **3:1** para texto grande e componentes de interface. |
| **Nível AAA** | O nível mais exigente da WCAG: razão de **7:1** para texto normal. |
| **Texto grande** | Para a WCAG, texto a partir de 24 px, ou 18,5 px quando em negrito. Como é mais fácil de ler, aceita contraste menor. |
| **WebAIM Contrast Checker** | Ferramenta gratuita na internet que calcula a razão de contraste entre duas cores. WebAIM vem de Web Accessibility In Mind (acessibilidade na web em mente). |
| **Material Design** | Sistema de design do Google, com guias de cores, tipografia e acessibilidade usado como referência. |
| **Texto alternativo (`alt`)** | Descrição em texto de uma imagem, lida em voz alta por leitores de tela para quem não enxerga a imagem. |

### Termos sobre tipografia

| Termo | O que significa |
| --- | --- |
| **Tipografia** | A escolha e o uso das letras: quais fontes, em que tamanho, com que espaçamento. |
| **Fonte (família tipográfica)** | Um conjunto completo de letras, números e símbolos com o mesmo desenho, como Lobster ou Poppins. |
| **Fonte primária e secundária** | A primária é usada nos títulos e dá personalidade. A secundária é usada no texto corrido e no que é interativo, e prioriza a leitura. |
| **Par tipográfico** | A combinação de duas fontes que funcionam bem juntas. |
| **Peso** | A espessura do traço da letra. Vai do fino ao grosso: Regular (400), Medium (500), SemiBold (600) e Bold (700). Os números são a escala padrão usada em programação. |
| **Negrito e itálico** | Negrito é o peso mais grosso e itálico é a versão inclinada. Algumas fontes não têm esses estilos prontos, e quando o programa os “inventa” o resultado fica distorcido (negrito ou itálico falso). |
| **Serifa** | Os pequenos “pés” nas pontas de algumas letras (como na fonte Times). **Sem serifa** são as letras de traço limpo, sem esses pés. |
| **Fonte script** | Fonte que imita letra manuscrita, com letras ligadas e traço contínuo. |
| **Fonte decorativa (display)** | Fonte feita para chamar atenção em tamanhos grandes, como títulos e letreiros, e não para textos longos. |
| **Caixa alta** | Escrever tudo em letras maiúsculas. |
| **Legibilidade** | A facilidade de reconhecer cada letra e cada palavra rapidamente. |
| **Hierarquia visual** | A organização de tamanhos, pesos e cores para mostrar o que é mais importante, de modo que o olhar saiba por onde começar. |
| **Entrelinha** | O espaço entre uma linha de texto e a seguinte. |
| **Tamanho / entrelinha (ex.: 16 / 24 px)** | O primeiro número é o tamanho da letra e o segundo é a altura total da linha. |
| **px e rem** | `px` (pixel) é um ponto da tela, uma medida fixa. `rem` é uma medida relativa ao tamanho de fonte que a pessoa configurou no aparelho (normalmente 1 rem = 16 px), por isso o texto cresce quando ela aumenta a fonte do sistema. |
| **Fonte reserva (fallback)** | Fonte substituta que aparece se a fonte principal não carregar, para o texto continuar legível. |
| **Google Fonts** | Biblioteca gratuita de fontes do Google, que podem ser usadas em sites e no Figma. |
| **Logotipo (logo)** | O nome da marca desenhado de um jeito próprio. No Camp Food, é o nome escrito em Lobster. |

### Termos sobre a tela do aplicativo

| Termo | O que significa |
| --- | --- |
| **Card** | Caixa que agrupa as informações de um item, como um produto e o preço. |
| **Chip** | Botãozinho arredondado usado como filtro (por exemplo, “Salgados”, “Doces”). |
| **Selo** | Etiqueta pequena que destaca algo, como o “Novo”. |
| **Hover** | O estado de quando o cursor do mouse passa por cima de um elemento. |
| **HTML** | Linguagem em que as páginas da web são escritas. Um arquivo `.html` abre no navegador. |
| **CSS** | Linguagem que define a aparência de uma página da web: cores, fontes e tamanhos. |

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## Parte 1: Paleta de cores

### Visão geral da paleta

<div align="justify">

A paleta da interface tem **seis azuis** e o **verde `#9DBF8D`**, que vem da logo e é usado também no app como cor de acento. A isso se somam as **demais cores da logo** e **quatro cores de apoio e estados**. A cor de identidade é o azul **`#628ECB`**. Cada cor é identificada pelo código, que é o valor usado no Figma.

</div>

| Grupo | Cores | Papel |
| --- | --- | --- |
| **Interface** | 6 azuis + 1 verde | Fundos, superfícies, destaques, botões, texto e acento verde |
| **Logo** | 6 cores | Identidade da marca, herdadas do banner (o verde `#9DBF8D` é compartilhado com a interface) |
| **Apoio e estados** | 4 cores | Texto, texto sobre escuro, sucesso em verde escuro e erro |

<div align="justify">

> **Versão interativa:** baixe o arquivo [`paleta-de-cores.html`](../assets/paleta-de-cores.html) e abra no navegador para copiar códigos, testar contrastes e ver a paleta aplicada numa tela.

</div>

---

### Cores da interface

<div align="justify">

Uma escala de azuis, do mais claro ao mais escuro, e um verde como contraponto natural.

</div>

| Cor | Código | RGB | Função | Uso na interface |
| --- | --- | --- | --- | --- |
| <img src="../assets/paleta/cor-F0F3FA.svg" width="64" alt="#F0F3FA"> | `#F0F3FA` | 240, 243, 250 | Fundo | Fundo das telas |
| <img src="../assets/paleta/cor-D5DEEF.svg" width="64" alt="#D5DEEF"> | `#D5DEEF` | 213, 222, 239 | Superfície | Cards, divisores e campos de texto |
| <img src="../assets/paleta/cor-B1C9EF.svg" width="64" alt="#B1C9EF"> | `#B1C9EF` | 177, 201, 239 | Realce suave | Chips, item selecionado e hover |
| <img src="../assets/paleta/cor-8AAEE0.svg" width="64" alt="#8AAEE0"> | `#8AAEE0` | 138, 174, 224 | Secundária | Ilustrações, ícones decorativos e barras de progresso |
| <img src="../assets/paleta/cor-628ECB.svg" width="64" alt="#628ECB"> | `#628ECB` | 98, 142, 203 | Primária (identidade) | Cabeçalhos, banners, ícones grandes e destaques |
| <img src="../assets/paleta/cor-395886.svg" width="64" alt="#395886"> | `#395886` | 57, 88, 134 | Ação e texto | Botões principais, links, títulos e item ativo da navegação |
| <img src="../assets/paleta/cor-9DBF8D.svg" width="64" alt="#9DBF8D"> | `#9DBF8D` | 157, 191, 141 | Acento (verde da logo) | Selos, destaques positivos e fundo de confirmações, sempre com texto `#1F2A3D` |

---

### Cores da logo

<p align="center">
  <img src="../assets/paleta/hero-logo.svg" alt="Seis cores da logo: #2F4D83, #6799D8, #1D3156, #76A4E0, #9DBF8D e #F5F8FD" width="100%"><br>
  <sub><em>Figura 2: Cores da logo do Camp Food</em></sub>
</p>

<div align="justify">

O “Camp” é quase o azul `#395886` e o “Food” é quase o `#628ECB`, o que mantém a logo coerente com as telas. O verde `#9DBF8D` é a mesma cor na logo e no app.

</div>

| Cor | Código | Onde aparece na logo | Relação com a interface |
| --- | --- | --- | --- |
| <img src="../assets/paleta/cor-2F4D83.svg" width="64" alt="#2F4D83"> | `#2F4D83` | Palavra “Camp” | `#395886` |
| <img src="../assets/paleta/cor-6799D8.svg" width="64" alt="#6799D8"> | `#6799D8` | Palavra “Food” | `#628ECB` |
| <img src="../assets/paleta/cor-1D3156.svg" width="64" alt="#1D3156"> | `#1D3156` | Contorno e visor do mascote | `#1F2A3D` |
| <img src="../assets/paleta/cor-76A4E0.svg" width="64" alt="#76A4E0"> | `#76A4E0` | Corpo e cúpula do mascote | `#8AAEE0` |
| <img src="../assets/paleta/cor-9DBF8D.svg" width="64" alt="#9DBF8D"> | `#9DBF8D` | Traço verde ao lado do nome | **A mesma cor**, usada também no app |
| <img src="../assets/paleta/cor-F5F8FD.svg" width="64" alt="#F5F8FD"> | `#F5F8FD` | Fundo do banner | `#F0F3FA` |

---

### Apoio e estados

<p align="center">
  <img src="../assets/paleta/hero-apoio.svg" alt="Quatro cores de apoio: #1F2A3D, Branco, #2E7D32 e #C62828" width="70%"><br>
  <sub><em>Figura 3: Cores de apoio e de estados</em></sub>
</p>

| Cor | Código | Função | Uso |
| --- | --- | --- | --- |
| <img src="../assets/paleta/cor-1F2A3D.svg" width="64" alt="#1F2A3D"> | `#1F2A3D` | Texto do corpo | Texto sobre fundos claros e sobre o verde `#9DBF8D` |
| <img src="../assets/paleta/cor-FFFFFF.svg" width="64" alt="#FFFFFF"> | `#FFFFFF` | Texto sobre escuro | Texto e ícones sobre `#395886`, `#2F4D83` e `#2E7D32` |
| <img src="../assets/paleta/cor-2E7D32.svg" width="64" alt="#2E7D32"> | `#2E7D32` | Sucesso (verde escuro) | Texto e ícones de sucesso sobre fundo claro, sempre com ícone ✓ |
| <img src="../assets/paleta/cor-C62828.svg" width="64" alt="#C62828"> | `#C62828` | Erro | Alertas e campos inválidos, sempre com ícone ✕ e texto |

<div align="justify">

Os estados **sempre levam ícone e texto**, para não depender só da cor (daltonismo).

</div>

---

### Contrastes testados

<div align="justify">

Razões calculadas pela fórmula do WCAG, a mesma do [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/). O mínimo é **4,5:1** para texto normal e **3:1** para texto grande e componentes de interface.

</div>

| Amostra | Combinação | Razão | Resultado |
| --- | --- | --- | --- |
| <img src="../assets/paleta/amostra-1.svg" width="48" alt="Aa"> | Texto do corpo<br><sub>`#1F2A3D` sobre `#F0F3FA`</sub> | 12,98:1 | AAA |
| <img src="../assets/paleta/amostra-2.svg" width="48" alt="Aa"> | Títulos e links<br><sub>`#395886` sobre `#F0F3FA`</sub> | 6,49:1 | AA |
| <img src="../assets/paleta/amostra-3.svg" width="48" alt="Aa"> | Botão principal<br><sub>`#FFFFFF` sobre `#395886`</sub> | 7,21:1 | AAA |
| <img src="../assets/paleta/amostra-4.svg" width="48" alt="Aa"> | Texto em card<br><sub>`#395886` sobre `#D5DEEF`</sub> | 5,33:1 | AA |
| <img src="../assets/paleta/amostra-5.svg" width="48" alt="Aa"> | Item selecionado<br><sub>`#1F2A3D` sobre `#B1C9EF`</sub> | 8,56:1 | AAA |
| <img src="../assets/paleta/amostra-6.svg" width="48" alt="Aa"> | Branco sobre `#628ECB`<br><sub>`#FFFFFF` sobre `#628ECB`</sub> | 3,36:1 | Só texto grande |
| <img src="../assets/paleta/amostra-7.svg" width="48" alt="Aa"> | Texto escuro sobre `#628ECB`<br><sub>`#1F2A3D` sobre `#628ECB`</sub> | 4,29:1 | Só texto grande |
| <img src="../assets/paleta/amostra-8.svg" width="48" alt="Aa"> | Texto escuro sobre o verde (selo e confirmação)<br><sub>`#1F2A3D` sobre `#9DBF8D`</sub> | 7,05:1 | AAA |
| <img src="../assets/paleta/amostra-9.svg" width="48" alt="Aa"> | Branco sobre o verde `#9DBF8D`<br><sub>`#FFFFFF` sobre `#9DBF8D`</sub> | 2,04:1 | Não passa |
| <img src="../assets/paleta/amostra-10.svg" width="48" alt="Aa"> | Verde `#9DBF8D` como ícone ou texto sobre `#F0F3FA`<br><sub>`#9DBF8D` sobre `#F0F3FA`</sub> | 1,84:1 | Não passa |
| <img src="../assets/paleta/amostra-11.svg" width="48" alt="Aa"> | Texto e ícone de sucesso<br><sub>`#2E7D32` sobre `#F0F3FA`</sub> | 4,62:1 | AA |
| <img src="../assets/paleta/amostra-12.svg" width="48" alt="Aa"> | Mensagem de erro<br><sub>`#FFFFFF` sobre `#C62828`</sub> | 5,62:1 | AA |
| <img src="../assets/paleta/amostra-13.svg" width="48" alt="Aa"> | Branco sobre `#2F4D83`<br><sub>`#FFFFFF` sobre `#2F4D83`</sub> | 8,37:1 | AAA |

<div align="justify">

**Decisões de acessibilidade**

- O azul **`#628ECB`** não chega a 4,5:1 nem com branco nem com texto escuro. Ele fica em cabeçalhos, ícones e elementos grandes (mínimo de 3:1), e texto sobre ele deve ser grande: a partir de 24 px, ou 18,5 px em negrito.
- O **botão principal** usa o azul `#395886` com texto branco (**7,21:1**, AAA).
- O verde **`#9DBF8D`** é usado como **fundo**, sempre com **texto `#1F2A3D`** (**7,05:1**, AAA). Texto branco sobre ela não passa (2,04:1), e como texto ou ícone sobre fundo claro ela também não passa (1,84:1).
- Por isso, **texto e ícones de sucesso** sobre fundo claro usam o verde escuro **`#2E7D32`**, a versão escura do `#9DBF8D` (4,62:1 sobre `#F0F3FA`, AA).
- Os azuis **`#6799D8`**, **`#76A4E0`**, **`#B1C9EF`** e **`#8AAEE0`** nunca são usados como cor de texto sobre fundo claro, por falta de contraste.

</div>

---

### Onde cada cor aparece na tela

| Elemento da tela | Descrição da cor | Código |
| --- | --- | --- |
| Cabeçalho | Azul médio, com texto grande e escuro | `#628ECB` |
| Fundo da tela | Azul mais claro | `#F0F3FA` |
| Campo de busca | Azul claro | `#D5DEEF` |
| Filtro selecionado | Azul suave | `#B1C9EF` |
| Ilustrações e miniaturas | Azul secundário | `#8AAEE0` |
| Botão principal | Azul escuro, com texto branco | `#395886` |
| Selo “Novo” e confirmação de pedido | Verde, com texto escuro e ícone ✓ | `#9DBF8D` |
| Texto e ícone de sucesso sobre fundo claro | Verde escuro, com ícone ✓ | `#2E7D32` |
| Mensagem de erro | Vermelho, com ícone ✕ e texto | `#C62828` |

---

### Por que azul e verde

<div align="justify">

- **Confiança.** O azul transmite segurança e calma, importantes num app em que colegas compram e vendem entre si.
- **Leveza de campus.** Os tons claros dão um clima universitário e descansam a vista em telas usadas várias vezes ao dia.
- **Coerência.** Uma escala de azuis cria hierarquia sem precisar de muitas cores e combina com a logo.
- **Comida em destaque.** O azul tende a reduzir o apetite, então as fotos dos produtos fazem o papel de cor quente da interface.
- **Verde que confirma.** O verde `#9DBF8D`, herdado da logo, traz um toque natural ligado à comida fresca e marca o que é positivo: novidades e confirmações.

</div>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## Parte 2: Tipografia

### Visão geral

<div align="justify">

O Camp Food usa **duas fontes**, as duas gratuitas no Google Fonts:

</div>

| Papel | Fonte | Peso | Onde aparece |
| --- | --- | --- | --- |
| **Primária** | **Lobster** | Regular (400), o único que ela tem | Logo, títulos de tela e títulos de seção |
| **Secundária** | **Poppins** | Regular (400), Medium (500), SemiBold (600) e Bold (700) | Texto corrido, botões, rótulos, legendas, preços e títulos de item |

<div align="justify">

A regra que organiza tudo: **Lobster só para a logo e para títulos curtos e grandes; Poppins para todo o resto**, em todas as telas do aplicativo e nos materiais do projeto.

</div>

### As duas fontes

<div align="justify">

**Lobster (primária)**

</div>

<p align="center">
  <img src="../assets/tipografia/lobster.png" alt="Alfabeto, acentos e números em Lobster, e a logo Camp Food escrita em Lobster" width="100%"><br>
  <sub><em>Figura 4: Fonte Lobster (primária) e a logo Camp Food escrita com ela</em></sub>
</p>

<div align="justify">

É uma fonte **script e decorativa**, de traço grosso e letras ligadas, com jeito de letreiro de lanchonete. Existe só no peso Regular, cobre os acentos do português (ã, õ, ç, á, é, í, ó, ú, â, ê, ô, à) e os números.

**Poppins (secundária)**

</div>

<p align="center">
  <img src="../assets/tipografia/poppins.png" alt="Alfabeto, acentos, números e pesos da fonte Poppins" width="100%"><br>
  <sub><em>Figura 5: Fonte Poppins (secundária) em seus quatro pesos</em></sub>
</p>

<div align="justify">

É uma fonte **sem serifa**, de formas geométricas e redondas, com letras bem abertas. Tem vários pesos, o que permite criar hierarquia usando só essa família, e também cobre os acentos do português.

</div>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## Por que Lobster e Poppins: os motivos

### 1. Identidade: o aplicativo precisa ter cara de campus, não de banco

<div align="justify">

Camp Food é um aplicativo de comida entre colegas. O Lobster tem aparência de cardápio e de letreiro de lanchonete: é simpática, informal e lembra comida feita com carinho. Com os azuis suaves da paleta, o resultado é amigável e jovem, adequado a estudantes que compram um salgado no intervalo,.

</div>

### 2. Contraste entre as duas fontes: o olhar entende a ordem de leitura

<div align="justify">

Um bom par tipográfico une fontes **diferentes o bastante** para a diferença ser clara. Aqui uma é decorativa, de traço grosso e ligado (Lobster), e a outra é neutra, geométrica e limpa (Poppins). Quem olha a tela percebe sem esforço: “isto é um título” (Lobster) e “isto é o conteúdo” (Poppins). Duas fontes parecidas entre si criariam uma diferença pequena que parece erro, e duas fontes decorativas competiriam pela atenção.

</div>

### 3. Legibilidade: cada fonte fica onde funciona melhor

<div align="justify">

A fonte decorativa ajuda a marca, mas atrapalha na leitura de textos longos, porque as letras ligadas e a inclinação exigem mais esforço dos olhos. Por isso o Lobster é limitado a **títulos curtos, em tamanho grande e nunca em caixa alta** (as maiúsculas script perdem a forma). Já o Poppins tem letras abertas e de contornos simples, que se distinguem bem em telas pequenas, e fica com tudo o que a pessoa precisa **ler com atenção ou tocar**: descrição de produto, preço, botões e mensagens.

</div>

### 4. Hierarquia: duas famílias bastam para organizar a tela

<div align="justify">

Em vez de usar muitas fontes, a hierarquia é criada pela combinação de **uma fonte de título** (Lobster) com **quatro pesos de uma fonte de texto** (Poppins). O Lobster marca os níveis mais altos (tela e seção), o Poppins SemiBold marca o título de cada item, o Regular é o texto comum e o Bold destaca o preço. Assim a pessoa bate o olho e sabe o que é mais importante.

</div>

### 5. Acessibilidade: tamanhos e contrastes pensados para ler com conforto

<div align="justify">

- O texto corrido tem **16 px** e a menor letra do aplicativo tem **12 px**, nunca menos que isso.
- As cores de texto foram escolhidas junto com a paleta e passam no nível AA ou AAA da WCAG (tabela mais abaixo).
- Botões e mensagens de estado usam letras em Poppins SemiBold, que é mais legível em tamanho pequeno do que o Lobster.
- Os tamanhos devem ser aplicados em unidades que acompanham a configuração de fonte do aparelho (`rem`), para quem precisa de letras maiores.

</div>

### 6. Coerência: a logo e as telas parecem da mesma marca

<div align="justify">

O nome “Camp Food” está escrito em Lobster na logo e os títulos das telas usam a mesma fonte. Isso cria uma ligação visual entre o que a pessoa vê na abertura do app e dentro de cada tela.

</div>

### 7. Praticidade: fácil de usar e de manter

<div align="justify">

As duas fontes estão no Google Fonts, são **gratuitas**, funcionam no Figma e em páginas da web, e suportam todos os acentos do português. Isso evita problema de licença e garante que a equipe e a banca vejam as mesmas letras.

</div>

### 8. Os riscos da escolha e como foram controlados

| Risco | Como foi tratado |
| --- | --- |
| O Lobster é difícil de ler em tamanho pequeno ou em frases longas. | Só aparece em títulos curtos e grandes (24 px ou mais). Títulos de item e rótulos usam Poppins. |
| O Lobster tem um peso só, então não existe negrito nem itálico verdadeiro. | Nunca se aplica negrito ou itálico no Lobster. Para dar ênfase, usa-se cor ou tamanho. |
| Letras script em caixa alta ficam ilegíveis. | O Lobster é sempre escrito em maiúsculas e minúsculas normais. |
| Se a fonte não carregar (internet lenta), o texto pode sair com outra letra. | Foram definidas fontes reserva: `Brush Script MT, cursive` para o Lobster e `Segoe UI, Arial, sans-serif` para o Poppins, para o texto continuar legível. |
| O “Food” da logo (`#6799D8`) tem contraste de 2,95:1 sobre branco, abaixo dos 3:1 mínimos. | Logotipos são isentos da regra de contraste da WCAG, e o nome da marca aparece também em títulos e em texto alternativo (`alt`), então a identidade não depende só dessa cor. |

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## O que acompanha as fontes

<div align="justify">

Escolher duas fontes não basta. É preciso definir **como** elas são usadas para o resultado ficar consistente. Esta seção reúne o que acompanha a escolha.

</div>

### Escala tipográfica

<div align="justify">

A escala é a lista dos tamanhos e pesos de cada tipo de texto. Ter uma escala fixa evita que cada tela invente tamanhos diferentes.

</div>

<p align="center">
  <img src="../assets/tipografia/escala.png" alt="Escala tipográfica do Camp Food, de título de tela a legenda" width="100%"><br>
  <sub><em>Figura 6: Escala tipográfica do Camp Food</em></sub>
</p>

| Uso | Fonte e peso | Tamanho / entrelinha | Cor | Exemplo |
| --- | --- | --- | --- | --- |
| Título de tela | Lobster 400 | 32 / 40 px | `#395886` | Pedidos do hall |
| Título de seção | Lobster 400 | 24 / 32 px | `#395886` | Salgados e lanches |
| Título de item | Poppins SemiBold 600 | 18 / 26 px | `#1F2A3D` | Coxinha de frango |
| Corpo | Poppins Regular 400 | 16 / 24 px | `#1F2A3D` | Sai do hall da UFAM em 10 minutos. |
| Corpo secundário | Poppins Regular 400 | 14 / 20 px | `#1F2A3D` | Vendido por um colega do ICET. |
| Botão | Poppins SemiBold 600 | 16 / 24 px | `#FFFFFF` sobre `#395886` | Pedir agora |
| Preço e ênfase | Poppins Bold 700 | 16 / 24 px | `#1F2A3D` | R$ 4,00 |
| Legenda e rótulo | Poppins Medium 500 | 12 / 16 px | `#1F2A3D` | Hall da UFAM |

### Quando usar cada peso do Poppins

| Peso | Quando usar |
| --- | --- |
| Regular (400) | Texto corrido, descrições e mensagens. |
| Medium (500) | Rótulos de campos, legendas e informações de apoio. |
| SemiBold (600) | Botões e títulos de item. |
| Bold (700) | Preços e destaques pontuais. |

### Espaçamento, alinhamento e tamanho das linhas

<div align="justify">

- **Entrelinha de 1,5** no texto corrido (16 px de letra com 24 px de linha). É a proporção usada como referência para leitura confortável em telas, inclusive pela WCAG no critério de espaçamento de texto.
- **Alinhamento à esquerda.** Texto justificado cria espaços irregulares entre as palavras e texto centralizado só funciona em títulos e frases curtas.
- **Linhas com cerca de 45 a 75 caracteres.** Linhas muito longas cansam, e em celular isso acontece naturalmente pela largura da tela.

</div>

### Cores do texto

<div align="justify">

As cores vêm da paleta da Parte 1. A tabela mostra o contraste calculado com a fórmula da WCAG:

</div>

| Combinação | Razão | Resultado |
| --- | --- | --- |
| Corpo `#1F2A3D` sobre `#F0F3FA` | 12,98:1 | AAA |
| Corpo `#1F2A3D` sobre `#FFFFFF` | 14,41:1 | AAA |
| Títulos Lobster `#395886` sobre `#F0F3FA` | 6,49:1 | AA |
| Títulos Lobster `#395886` sobre `#FFFFFF` | 7,21:1 | AAA |
| Botão `#FFFFFF` sobre `#395886` | 7,21:1 | AAA |

### Regras de uso resumidas

| Faça | Evite |
| --- | --- |
| Usar Lobster só na logo e em títulos curtos e grandes. | Usar Lobster em parágrafos, botões, rótulos ou letras pequenas. |
| Escrever o Lobster com maiúsculas e minúsculas normais. | Escrever o Lobster em caixa alta. |
| Dar ênfase ao Lobster com cor ou tamanho. | Aplicar negrito ou itálico no Lobster. |
| Usar Poppins em todo o texto corrido e interativo. | Misturar uma terceira fonte. |
| Manter o corpo em 16 px e nunca abaixo de 12 px. | Reduzir o tamanho para “caber” mais coisa na tela. |
| Garantir texto escuro sobre fundo claro nos níveis AA ou AAA. | Usar azuis claros (`#6799D8`, `#76A4E0`, `#B1C9EF`, `#8AAEE0`) como cor de texto. |

### A logo

<div align="justify">

A palavra **Camp Food** é escrita em **Lobster**, a mesma fonte dos títulos. “Camp” usa `#2F4D83` e “Food” usa `#6799D8`, as duas cores da logo. O traço contínuo e arredondado lembra um letreiro e comunica acolhimento, o clima de comprar e vender entre colegas. A logo é a **única** aplicação do Lobster fora dos títulos.

</div>

### Como a tipografia se liga às heurísticas de Nielsen e à acessibilidade

| Heurística | Onde aparece na tipografia |
| --- | --- |
| **4. Consistência e padrões** | A mesma fonte tem sempre o mesmo papel em todas as telas: Lobster nos títulos, Poppins no restante. |
| **8. Design estético e minimalista** | Apenas duas fontes e uma escala fechada de tamanhos, sem excesso de variações. |
| **Acessibilidade (exigida no enunciado do trabalho)** | Corpo de 16 px, mínimo de 12 px, contraste AA ou AAA e fontes reserva. |

### Como usar nas páginas da web

```html
<link href="https://fonts.googleapis.com/css2?family=Lobster&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
```

```css
h1, h2 { font-family: "Lobster", "Brush Script MT", cursive; font-weight: 400; }
body   { font-family: "Poppins", "Segoe UI", Arial, sans-serif; }
```

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>

---

## Referências

<div align="justify">

- [Google Fonts: Lobster](https://fonts.google.com/specimen/Lobster)
- [Google Fonts: Poppins](https://fonts.google.com/specimen/Poppins)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Material Design: princípios de acessibilidade](https://m3.material.io/foundations/overview/principles)
- [Material Design: tipografia](https://m3.material.io/styles/typography/overview)

UFAM · 2026

</div>

<p align="center"><a href="#topo">↑ Voltar ao topo</a> &nbsp;·&nbsp; <a href="#menu">☰ Menu geral</a></p>


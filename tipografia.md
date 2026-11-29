<p align="center">
  <img src="/assets/tipografia/lobster.png" alt="Amostra da fonte Lobster e da logo Camp Food escrita em Lobster" width="100%">
</p>

# Tipografia — Camp Food

**Uma fonte com personalidade para os títulos e a logo, e uma fonte limpa para tudo o que é lido e tocado**  
Interação Humano-Computador · Universidade Federal do Amazonas (UFAM)

[Fontes](#-fontes-escolhidas) · [Escala](#-escala-tipográfica) · [Logo](#-a-logo) · [Legibilidade](#-legibilidade-e-acessibilidade) · [Justificativa](#-por-que-lobster-e-poppins) · [Voltar ao README](/README.md)

---

## ● Visão geral

O Camp Food usa **duas famílias**, ambas gratuitas no [Google Fonts](https://fonts.google.com/):

| Papel | Fonte | Onde aparece |
| --- | --- | --- |
| **Primária** | **Lobster** (Regular 400) | Logo, títulos de tela e títulos de seção |
| **Secundária** | **Poppins** (400, 500, 600 e 700) | Corpo de texto, botões, rótulos, legendas, preços e títulos de item |

A regra é simples: **Lobster só para títulos curtos e para a logo; Poppins para todo o resto**, em todas as telas do aplicativo e nos materiais do projeto (como a [paleta de cores](paleta-de-cores.md)).

---

## ● Fontes escolhidas

### Primária: Lobster

<p align="center">
  <img src="/assets/tipografia/lobster.png" alt="Alfabeto, acentos e números em Lobster" width="100%">
</p>

- Fonte **script** de traço grosso e conectado, com aparência de letreiro, simpática e fácil de reconhecer.
- Existe **só no peso Regular (400)**. Por isso, nunca se aplica negrito nem itálico (o navegador inventaria uma versão falsa e distorcida).
- Cobre os acentos do português (ã, õ, ç, á, é, í, ó, ú, â, ê, ô, à) e os números.
- Usada em **tamanhos grandes e textos curtos**, sem caixa alta.

### Secundária: Poppins

<p align="center">
  <img src="/assets/tipografia/poppins.png" alt="Alfabeto, acentos, números e pesos da fonte Poppins" width="100%">
</p>

- Fonte **sem serifa geométrica**, com letras abertas e redondas, aparência moderna e boa leitura em telas pequenas.
- Tem vários pesos, o que permite criar hierarquia só com a mesma família.
- Cobre os acentos do português e números de altura uniforme, bons para preços e horários.
- Usada em **textos longos e em tudo que é interativo**.

---

## ● Escala tipográfica

<p align="center">
  <img src="/assets/tipografia/escala.png" alt="Escala tipográfica do Camp Food, de título de tela a legenda" width="100%">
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

Nada fica abaixo de **12 px** e o texto de leitura corrida fica em **16 px**.

---

## ● A logo

A palavra **Camp Food** é escrita em **Lobster**, a mesma fonte dos títulos. Assim a logo e as telas parecem da mesma família.

- “Camp” em `#2F4D83` e “Food” em `#6799D8`, as duas cores da logo.
- O traço contínuo e arredondado do Lobster lembra um letreiro de lanchonete e transmite acolhimento, que é o clima de comprar e vender entre colegas no campus.
- A logo é a **única** aplicação de Lobster fora de títulos.

---

## ● Legibilidade e acessibilidade

- **Lobster só em títulos curtos e grandes.** Letras script conectadas cansam a leitura em frases longas e em tamanho pequeno. Por isso os títulos de item, rótulos e botões usam Poppins.
- **Sem caixa alta em Lobster**, porque as maiúsculas script perdem a forma.
- **Corpo em 16 px com entrelinha de 24 px** (1,5), conforme as boas práticas de leitura em telas.
- **Contraste dos textos**, calculado pela fórmula do WCAG (a mesma do [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)):

| Combinação | Razão | Resultado |
| --- | --- | --- |
| Corpo `#1F2A3D` sobre `#F0F3FA` | 12,98:1 | AAA |
| Corpo `#1F2A3D` sobre `#FFFFFF` | 14,41:1 | AAA |
| Títulos Lobster `#395886` sobre `#F0F3FA` | 6,49:1 | AA |
| Títulos Lobster `#395886` sobre `#FFFFFF` | 7,21:1 | AAA |
| Botão `#FFFFFF` sobre `#395886` | 7,21:1 | AAA |

- **A logo** usa `#6799D8` em “Food”, que tem 2,95:1 sobre branco. Logotipos são isentos da regra de contraste do WCAG, e o nome aparece também em textos acessíveis (`alt`) e nos títulos, por isso a identidade não depende só dessa cor.
- **Texto ampliável.** Os tamanhos devem respeitar a configuração de fonte do sistema (ao usar `rem` ou `sp`), para quem precisa de letras maiores.
- **Ícones de confirmação (✓, ✕) não vêm das fontes.** Nem Lobster nem Poppins têm esses símbolos, então eles são ícones à parte, como definido na seção de ícones.

---

## ● Por que Lobster e Poppins

- **Identidade.** O Lobster dá personalidade e um clima de “lanchonete do campus”, e a combinação com os azuis suaves da paleta deixa o app amigável e jovem.
- **Contraste entre as duas.** Uma fonte decorativa de traço grosso e uma geométrica neutra formam um par fácil de distinguir: o olhar entende o título e depois lê o conteúdo.
- **Legibilidade.** Poppins tem letras abertas e formas redondas, que funcionam bem em telas pequenas, e o Lobster fica restrito onde é grande e curto.
- **Hierarquia sem excesso.** Duas famílias bastam: o Lobster marca os títulos e a variação de peso do Poppins (400, 500, 600, 700) cuida do resto.
- **Fácil de usar.** As duas estão no Google Fonts, são gratuitas, funcionam no Figma e na web, e têm os acentos do português.

### Como usar no código

```html
<link href="https://fonts.googleapis.com/css2?family=Lobster&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
```

```css
h1, h2 { font-family: "Lobster", cursive; font-weight: 400; }
body   { font-family: "Poppins", "Segoe UI", Arial, sans-serif; }
```

---

## ● Referências

- [Google Fonts — Lobster](https://fonts.google.com/specimen/Lobster)
- [Google Fonts — Poppins](https://fonts.google.com/specimen/Poppins)
- [Material Design — Typography](https://m3.material.io/styles/typography/overview)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

UFAM · 2026

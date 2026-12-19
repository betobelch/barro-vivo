<div align="center">

# Barro Vivo · Landing page de ateliê de cerâmica

**Página de venda de aulas para um ateliê de cerâmica fictício em São Paulo, feita só com HTML e CSS num único arquivo, com peças e gráfico desenhados em código.**

[![Demo ao vivo](https://img.shields.io/badge/demo-ao%20vivo-1E40AF?style=flat-square)](https://betobelch.github.io/barro-vivo/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](LICENSE)

🇧🇷 Português · [🇺🇸 English](README.en.md)

**[Abrir a página](https://betobelch.github.io/barro-vivo/)**

</div>

![Topo da página: "Uma xícara feita por você. Queimada a 1.240 °C.", botão de reserva da aula experimental e um vaso, uma tigela e uma caneca desenhados só com CSS](docs/1-topo.webp)

> Barro Vivo é uma marca fictícia criada para demonstração. Preços, textos e planos são inventados; endereço, horário e WhatsApp do rodapé são placeholders.

## O problema

Ateliês e escolas de ofício vendem uma experiência, não um produto de prateleira. Quem nunca tocou em argila precisa
entender o que vai fazer, quanto tempo leva, o que leva para casa e quanto custa, antes de reservar. Muitas páginas
desse tipo usam fotos genéricas de banco de imagem e textos vagos, pesam vários megabytes e não passam a sensação de
quem entende do assunto.

## A solução

Uma landing page completa, de um arquivo só, que explica a experiência do começo ao fim e conduz para a reserva:

- **Abertura** com a promessa, a chamada para a aula experimental e três peças de cerâmica (vaso, tigela e caneca) desenhadas só com CSS, que escalam com a tela.
- **Aulas** em três formatos: torno, modelagem manual e esmaltação.
- **Processo** em cinco etapas, com um **gráfico em SVG da curva de queima** (biscoito a 950 °C, esmalte a 1.240 °C).
- **Esmaltes:** celadon, azul cobalto, tenmoku e branco fosco.
- **Planos** com três opções, uma em destaque, **dúvidas frequentes** e **formulário de reserva**.
- **Detalhes do ofício de verdade:** temperaturas de queima, retração de cerca de 12% e nomes reais de esmaltes, para a página soar como quem dá a aula.

| | | |
|---|---|---|
| ![As cinco etapas do processo com o gráfico da curva de queima](docs/2-processo.webp) | ![Os três planos, com o do meio em destaque](docs/3-planos.webp) | ![Três telas no celular](docs/4-celular.webp) |

### Decisões de design

- **Uma cor forte só:** o azul cobalto aparece no processo, nos botões e no plano em destaque; o resto usa neutros levemente esverdeados.
- **Peças em CSS**, com larguras em porcentagem e `aspect-ratio`, em vez de fotos: carregam instantaneamente e ficam nítidas em qualquer tela.
- **Numeração só onde há sequência:** as cinco etapas são uma lista ordenada de verdade.

## Tecnologias

HTML semântico, CSS (variáveis, grid, flexbox, `aspect-ratio`), SVG escrito à mão e um script mínimo para o aviso do
formulário de exemplo. Fontes do Google Fonts (Instrument Serif, Hanken Grotesk e DM Mono), com fontes do sistema
como reserva.

## Resultado

- **No ar** no [GitHub Pages](https://betobelch.github.io/barro-vivo/) e como demo no portfólio [Bit & Traço](https://any.bittracos.workers.dev/demos/barro-vivo/).
- **Um único arquivo de cerca de 28 KB**, sem nenhuma imagem: toda a ilustração é CSS e SVG.
- **Acessível:** links e botões com no mínimo 44 px, foco visível no teclado, `<label>` em todos os campos, `aria-label` no gráfico e nas peças, margem lateral mínima de 16 px e rolagem suave só para quem não pediu movimento reduzido.
- **Responsiva:** layout fluido que vira uma coluna em telas estreitas.

## Como rodar

Não há build nem dependências. Abra o `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
# acesse http://localhost:8000
```

Para publicar, envie o `index.html` para qualquer hospedagem estática.

## Como adaptar

**Cores e tipografia:** tudo fica nas variáveis do `:root`, no topo do CSS. Para mudar a cor principal, altere só `--accent`.

| Variável | Uso |
| --- | --- |
| `--accent` | Cor forte: seção do processo, botões e plano em destaque |
| `--ground` | Fundo da página |
| `--ink` | Texto principal e rodapé |
| `--muted` | Texto secundário |
| `--line` | Linhas e bordas |
| `--glaze-*` | Cores das peças da abertura |
| `--display`, `--body`, `--mono` | Famílias tipográficas |

**Conteúdo:** os textos estão direto no HTML, um bloco `<section>` por seção. Para trocar de marca, edite o `<title>`,
a `meta description`, o nome no cabeçalho e no rodapé, os planos e os placeholders do rodapé (`[ENDEREÇO DO ATELIÊ]`,
`[HORÁRIO DE FUNCIONAMENTO]`, `[WHATSAPP]`).

**Gráfico da queima:** SVG com `viewBox="0 0 580 256"`. Eixo X: 0 a 16 horas, 30,75 px por hora, começando em
x = 48. Eixo Y: 0 a 1.300 °C, com 0 °C em y = 220 e cerca de 0,138 px por grau. Para mudar a curva, edite os pontos do
`<polyline>` e do `<polygon>` com essas escalas e mova o marcador do pico.

**Formulário:** não envia dados; o script no fim do arquivo cancela o envio e mostra uma mensagem de exemplo. Para uso
real, troque esse trecho pela chamada ao seu back-end ou a um serviço de formulários.

## Estrutura

```
index.html
├── <style>    tokens em :root, depois um bloco de CSS por seção
├── <body>     abertura, aulas, processo, esmaltes, planos, dúvidas, reserva, rodapé
└── <script>   só o aviso do formulário de exemplo
docs/          capturas de tela
```

## Licença

[MIT](LICENSE). A marca Barro Vivo é fictícia.

---

<div align="center">

Feito por **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>

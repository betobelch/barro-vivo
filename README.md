# Barro Vivo

Landing page de exemplo para um ateliê de cerâmica fictício em São Paulo. O projeto serve como peça de portfólio: mostra uma página completa de venda de aulas, feita só com HTML e CSS, em um único arquivo.

> Barro Vivo é uma marca fictícia criada para demonstração. Preços, textos e planos são inventados, e o endereço, o horário e o WhatsApp do rodapé são placeholders.

## O que a página tem

- **Abertura** com título, chamada para a aula experimental e três peças de cerâmica (vaso, tigela e caneca) desenhadas só com CSS.
- **Aulas** em três formatos: torno, modelagem manual e esmaltação.
- **Processo** em cinco etapas, com um gráfico em SVG da curva de queima de esmalte (1.240 °C) e a linha da queima de biscoito (950 °C).
- **Esmaltes**: celadon, azul cobalto, tenmoku e branco fosco.
- **Planos** com três opções, uma delas em destaque.
- **Dúvidas** frequentes.
- **Reserva** com formulário de demonstração.
- **Rodapé** com os placeholders de contato.

## Como usar

Não há build nem dependências. Escolha uma das opções:

1. Abra o `barro-vivo.html` direto no navegador.
2. Ou sirva a pasta localmente, por exemplo:

   ```bash
   python3 -m http.server 8000
   ```

   e acesse `http://localhost:8000/barro-vivo.html`.

Para publicar, envie o arquivo para qualquer hospedagem estática. Se quiser que ele seja a página inicial, renomeie para `index.html`.

As fontes (Instrument Serif, Hanken Grotesk e DM Mono) vêm do Google Fonts por link. Sem internet, a página usa as fontes de reserva do sistema.

## Estrutura do arquivo

```
barro-vivo.html
├── <style>    tokens em :root, depois um bloco de CSS por seção
├── <body>     abertura, aulas, processo, esmaltes, planos, dúvidas, reserva, rodapé
└── <script>   só o aviso do formulário de exemplo
```

## Personalização

### Cores e tipografia

Tudo fica nas variáveis do bloco `:root`, no topo do CSS.

| Variável | Uso |
| --- | --- |
| `--accent` | Cor forte da página: seção do processo, botões e plano em destaque |
| `--ground` | Fundo da página |
| `--ink` | Texto principal e rodapé |
| `--muted` | Texto secundário |
| `--line` | Linhas e bordas |
| `--glaze-*` | Cores das peças desenhadas na abertura |
| `--display`, `--body`, `--mono` | Famílias tipográficas |

Para mudar a cor principal, altere só `--accent`.

### Conteúdo

Os textos estão direto no HTML, uma seção por bloco `<section>`. Para trocar de marca, edite:

- o `<title>` e a `meta description`;
- o nome no cabeçalho e no rodapé;
- os valores e os itens dos planos;
- os placeholders do rodapé (`[ENDEREÇO DO ATELIÊ]`, `[HORÁRIO DE FUNCIONAMENTO]`, `[WHATSAPP]`).

### Gráfico da queima

O gráfico é um SVG escrito à mão, com `viewBox="0 0 580 256"`. Eixo X: 0 a 16 horas, 30,75 px por hora, começando em x = 48. Eixo Y: 0 a 1.300 °C, com 0 °C em y = 220 e cerca de 0,138 px por grau. Para mudar a curva, edite os pontos do `<polyline>` e do `<polygon>` com essas escalas e mova o marcador do pico.

### Formulário

O formulário não envia dados: o script no fim do arquivo cancela o envio e mostra uma mensagem de exemplo. Para uso real, troque esse trecho pela chamada ao seu back-end ou a um serviço de formulários.

## Decisões de design

- **Uma cor forte só.** O azul cobalto aparece na seção do processo, nos botões e no plano em destaque. O resto da página usa tons neutros levemente esverdeados.
- **Peças em CSS.** O vaso, a tigela e a caneca usam larguras em porcentagem e `aspect-ratio`, então escalam junto com a coluna em qualquer largura de tela.
- **Detalhes do assunto.** As temperaturas de queima, a retração de cerca de 12% e os nomes dos esmaltes seguem a cerâmica real.
- **Numeração só onde há sequência.** As cinco etapas do processo são uma lista ordenada de verdade.

## Responsividade e acessibilidade

- Layout fluido com flexbox e grid, que quebra em uma coluna em telas estreitas.
- Margem lateral mínima de 16 px em qualquer largura.
- Links e botões com altura mínima de 44 px.
- Foco visível no teclado, rótulos (`<label>`) em todos os campos e `aria-label` no gráfico e nas peças.
- A rolagem suave só é ativada quando o usuário não pediu movimento reduzido.

## Licença

[Defina a licença do projeto aqui.]

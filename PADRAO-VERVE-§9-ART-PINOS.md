# Ficha §9: Tratamento Assinatura, ART PINOS

> Prévia: https://amyybligth.github.io/artpinos-melhoria-preview/ (repositório `artpinos-melhoria-preview`).
> O site oficial (artpinos/artpinos) continua intocado. A troca é decisão da dona, peça por peça.
>
> **Nota de fonte:** o arquivo `PADRAO-VERVE-§9-ASSINATURA.md` não estava acessível nesta sessão:
> não está em nenhum repositório do estúdio nem na memória do projeto.
> Esta ficha segue os quatro campos pedidos no briefing da rodada 3, (a) a (d), e usa como
> régua de acabamento a prévia **Life Captured** (`life-captured-preview`: `brief-v2.md` e `index.html`).
> De lá vêm: animação contínua e visível mesmo com *reduced-motion*, nenhum zoom em foto real,
> revelação por máscara, deriva contínua e "nada inventado".

## Frase de bar
**"O site em que tu aplainas a tábua."**

## (a) Lógica de layout herdada do ritual da marceneira

A página é **a bancada vista de cima**. Cada seção é um momento do ofício. Desde a rodada 4, a ordem segue
a decisão de quem chega pelo Google: primeiro a promessa (a tábua), depois a prova (as peças dela e o Instagram real),
depois a ferramenta (o 3D com preço), e só então o restante.

| Cena | Seção (texto dela, mantido) | Objeto da oficina que dá o layout |
|---|---|---|
| 01 · A tábua | Hero: "Madeira com assinatura, feita só para você." | **A tábua de pinus bruta sobre a bancada, a plaina e a fita métrica** |
| 02 · A bancada | "Feito pela ART PINOS." | **Peças reais deitadas na bancada**, presas com fita crepe, legenda a lápis; filtro = **marcas na fita métrica** |
| 03 · O risco | "Monte sua peça em 3D." | A prancheta: régua no topo da visualização. O configurador aparece como o lugar do risco |
| 04 · As linhas | "Peças feitas sob medida, do pinus ao planejado." | Tábuas numeradas a lápis (Nº 01, 02…) e **fita métrica que corre junto com o trilho** |
| 05 · Uma ou muitas | "Uma peça única ou muitas peças." | Uma tábua sozinha × **pilha de tábuas** (atacado) |
| 06 · Do risco à peça | "Da sua ideia até a peça pronta." | **Uma tábua que muda de estado conforme se rola**: risco a lápis → cotas ("sua medida", "altura") → plaina → peça real (aparador de pinus de três portas) |
| 07 · O pinus | "Por que pinus?" | **Anéis de crescimento** de um tronco que se desenham ao rolar ("madeira de cultivo") |
| 08 · Dúvidas | FAQ | Notas numeradas a lápis |
| 09 · Ficha | "Conte sua ideia." | **Ficha de pedido** pautada (o formulário dela, os mesmos campos) |
| 10 · Onde | "Onde a ART PINOS está." | Mapa riscado a lápis sobre madeira |

Materiais do layout: a madeira é **desenhada em código**: veio, nós, marcas de serra, marcas de lápis.
Nada de textura fotográfica de banco. O lápis é grafite. A fita métrica é o amarelo `#FFC857` da própria paleta.
Os traços de cota são o laranja `#F4A24A`, o mesmo das cotas do configurador.

## (b) Interação assinatura: o verbo da marceneira

**APLAINAR.** O hero **é** uma tábua de pinus bruta: acinzentada, com marcas de serra e riscos a lápis
("sua medida", a marca de triângulo do marceneiro).
- **Ao rolar** a página, ou **ao arrastar a plaina** com o dedo ou o mouse, a plaina desce pela tábua:
  - a camada bruta sai em faixas;
  - **cavacos enrolados** voam;
  - o veio claro do pinus aparece;
  - a fita métrica ao lado mede de 0 a 100 cm.
- No fim, a **peça acabada real** surge na tábua (foto deles: a tábua em formato de folha) e o lema dela,
  **"Sua ideia vira madeira."**, é escrito a lápis.
- Gesto central: **da tábua bruta à peça**.
- Também funciona pelo teclado: a plaina é um controle deslizante, com setas e Page Down.

**Por que manter o gesto recomendado, e não trocar.** Procurei no material real um gesto mais forte. O candidato era
"montar no 3D", mas o configurador já é uma ferramenta, não um rito, e precisa ficar intocado.
Aplainar é literalmente o que o texto dela defende:
> "O pinus é uma madeira de cultivo, clara, leve e fácil de trabalhar. **Isso permite acabamento fino**…"

O gesto prova a frase. A marca de lápis "sua medida" também é dela: estava no código original da dona,
como ilustração de cota no hero.

## (c) 3 elementos assinatura, tirados do material real

1. **O lema "Sua ideia vira madeira."**: a frase da marca vira o clímax do gesto, escrita a lápis na tábua aplainada.
2. **As fotos reais das peças**: a tábua em folha é a peça revelada pela plaina; o aparador de pinus de três portas
   é o fim da cena "Do risco à peça"; as demais estão na bancada, com as legendas reais.
3. **O configurador 3D e a sua linguagem de cotas**: as linhas laranja de "Medidas" (cm) viram o idioma gráfico
   do site inteiro: fita métrica, cotas a lápis e o "sua medida" da dona. As cotas do risco não trazem números: as medidas de cada peça real não estão no site, então não as invento.

## (d) Proibições em relação à rodada 2

1. **Nada de ritmo genérico de seções** (título + parágrafo + grade, repetido): cada cena tem um objeto da oficina como palco.
2. **Nada de faixa/marquee de enchimento.** A faixa animada da rodada 2 sai.
3. **Nada de grade padrão de cards nem chips de filtro comuns na galeria.** A galeria é a bancada; o filtro é a fita métrica.
4. **Nada de zoom/Ken Burns/escala em foto real.** Saem a aproximação lenta da foto do hero e o zoom ao passar o mouse.
   O movimento é da madeira, da plaina e das molduras, nunca da foto da peça.
5. **Nada de decoração sem verbo.** Saem o selo girando e o brilho cônico da rodada 2: giram, mas não fazem nada da oficina.
6. **Nada de "sobe 28 px e aparece" igual em tudo.** Cada revelação imita um gesto: risco de lápis que se desenha,
   tábua que desliza na bancada, plaina que passa.
7. **Nada de madeira de banco de imagem nem foto emprestada.** Madeira só desenhada em código; fotos só as deles.

## Âncoras intocáveis
- Logotipo, paleta (`#EAE4D8 #F7F5F0 #72543D #35271F #171715` + amarelo/laranja da marca), Fraunces + Manrope e os textos dela.
- Configurador 3D: modelos, preços e comportamento sem mudança. Só a moldura em volta (cena "O risco") é nova.
- Honestidade: nada de avaliações, horário, endereço ou serviço inventado (sem avaliações verificáveis em 20/12/2026).

## Movimento e *reduced-motion*
Segue a régua do estúdio na Life Captured: **o movimento continua visível mesmo com *reduced-motion***, porque o aparelho
da dona usa essa configuração e, na rodada 2, isso deixou o site parado para ela.
Duas salvaguardas:
- (1) nada pisca, e nenhuma foto é escalada;
- (2) existe um botão **"Pausar movimento"**, para cumprir a pausa de conteúdo animado (WCAG 2.2.2).

A plaina é sempre conduzida pelo visitante.

## Teste de cheiro §9
- **Teste da troca:** trocando o nome e as fotos, o site serviria a outra marcenaria? Só se ela também aplainar
  pinus, tiver "Sua ideia vira madeira." e o mesmo configurador. O esqueleto (tábua → plaina → peça) é desta marca.
- **Verbos do esqueleto:** aplainar (hero), medir (fita), riscar (cotas, lápis), deitar na bancada (galeria),
  montar (3D), empilhar (atacado), transformar (do risco à peça), crescer (anéis), anotar (ficha), entregar.
- **Frase de bar:** "o site em que tu aplainas a tábua."

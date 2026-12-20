# Revisão crítica — Rodada 4 (ART PINOS, prévia)

> Escrita **antes** de qualquer mudança de código. Base: a prévia ao vivo no commit `ff30adf`
> (rodada 3 + veio irregular), em https://amyybligth.github.io/artpinos-melhoria-preview/.
> O site oficial (artpinos/artpinos) não foi tocado.
>
> Queixa da dona: "muito pesado, muito lento, não está tão fluido; tem diversas partes conflitantes".
> Meta: quem chega pelo Google pensa "vou fechar esse negócio".

## Como medi

- **Aparelho simulado (classe Galaxy A17):** tela de 390×844 com densidade 2× e toque, e processador 4× mais lento que o da máquina de teste (Chrome DevTools).
- **Rede simulada:** "4G lento", com 150 ms de latência, 1,6 Mbps de descida e cache desligado.
- **Ferramentas:** Playwright + Chrome DevTools Protocol. O script de medição é o `measure.js`.
- **Thread ocupada parada:** quanto do tempo a thread principal fica ocupada **sem ninguém tocar na tela**, medido em 3 s.
  - É o que esquenta o celular, gasta bateria e deixa o toque atrasado.
  - 100% significa que o aparelho nunca descansa.
- **Fluidez:** o hero é rolado por código durante 160 quadros e o site inteiro durante 400 quadros. Registro a média de quadros por segundo (fps) e a porcentagem de quadros acima de 34 ms (travadas).
- **Limitação:** o teste roda sem placa de vídeo (renderização por software), então os números absolutos são piores que num A17 real. Antes e depois foram medidos **do mesmo jeito**, então a comparação vale.

## (a) Diagnóstico de performance — ANTES

| Medida | ANTES |
|---|---|
| Peso transferido no primeiro carregamento | **262 KB** |
| Peso total ao rolar o site inteiro (fotos + 3D) | **987 KB**, em 23 requisições |
| Imagens (total) | 656 KB |
| Biblioteca 3D (three.js r128) | 148 KB comprimidos (603 KB para o celular processar) |
| Fontes (Fraunces + Manrope) | 135 KB |
| HTML (CSS + JS embutidos) | 48 KB comprimidos (151 KB brutos) |
| Primeira pintura (FCP) / maior pintura (LCP) | 1,08 s / 1,08 s |
| Tempo bloqueado na carga (TBT) | **928 ms** |
| Thread ocupada parada no topo | **100%** |
| Thread ocupada parada na galeria | **90%** |
| Thread ocupada parada no 3D | **100%** |
| Aplainar: fps / quadros travados | **25 fps / 46%** (pior quadro: 67 ms) |
| Rolar o site inteiro: fps / travados | 30 fps / 24% (pior quadro: 583 ms) |
| Altura da página no celular | **19.684 px** (≈ 23 telas) |

### O que deixa o site pesado num Android intermediário, em ordem de culpa

1. **O hero redesenha a tábua inteira a cada quadro, mesmo parado.**
   - A cada quadro, o canvas recompõe duas imagens do tamanho da tábua, o brilho que varre, a faixa de corte e as aparas.
   - Também nasce uma apara a cada ~40 quadros sem ninguém aplainar.
   - Por isso a thread principal fica em 100% no topo: o celular esquenta antes de a pessoa ler o título.
2. **Gerar a madeira trava a carga.**
   - O veio é desenhado em milhares de traços separados, um por segmento.
   - A tábua é gerada duas vezes: de novo quando a fonte termina de carregar, só para escrever "sua medida".
   - A madeira das cenas 06 e 10 é codificada em JPEG de forma síncrona (`toDataURL`).
   - Somado, isso dá a maior parte dos 928 ms de TBT.
3. **Um laço de animação roda para sempre na página inteira.**
   - Ele mede o tamanho de duas seções a cada quadro, mesmo quando nenhuma das duas está na tela.
   - Há também um temporizador de revelação a cada 1,2 s que nunca para.
4. **16 cartões da galeria flutuando sem parar**, cada um com sombra grande, e um fundo com `mix-blend-mode: multiply` sobre a seção inteira.
   - Animam também fora da tela.
   - É a causa dos 90% ocupados na galeria.
5. **O configurador 3D renderiza a cena com sombras suaves a cada quadro**, mesmo depois que o giro automático para e nada mais se move: 100% ocupado.
   - Além disso, a biblioteca (148 KB, 603 KB para processar) começa a baixar 900 px antes da seção, quando a pessoa ainda está olhando a galeria, e compete com as fotos.
6. **Desfoque de fundo (`backdrop-filter`) em elementos fixos e repetidos.**
   - Está no menu fixo, no botão de pausa fixo e nas 11 etiquetas do trilho.
   - Num Android médio, desfoque sobre conteúdo que rola é dos efeitos mais caros.
7. **O botão flutuante de WhatsApp pulsa animando `box-shadow`**, o que repinta o botão em todo quadro, para sempre.
8. **Fotos maiores que o espaço onde aparecem.**
   - A galeria baixa fotos de 780 px para cartões de 160 a 330 px no celular.
   - As miniaturas de 52 px do visualizador carregam as 16 fotos em tamanho cheio.
   - `hero.webp` (74 KB) tem prioridade máxima de carga, mas só aparece depois de 55% do aplainar: compete com as fontes pela primeira pintura.
9. **Textura `--wood` feita com filtro SVG (`feTurbulence`)** pintada atrás dos 11 cartões do trilho e no fundo da galeria. O filtro é recalculado a cada pintura nova.
10. **CSS morto da versão original e da rodada 2**: selo, tilt, grão, glow, marquee e mini-foto do hero, entre outros, ainda são carregados e analisados.

## (b) Conflitos — onde os elementos brigam

1. **No celular, a primeira tela não tem nenhum botão de pedir orçamento.**
   - O texto de apoio e os botões só aparecem **depois** do aplainar, a 150% da altura da tela de rolagem.
   - O botão flutuante só aparece depois de 520 px rolados.
   - Quem chega pelo Google lê o título, vê uma tábua e não sabe o que fazer. **O conflito maior: a assinatura come a conversão.**
2. **O aplainar no celular é longo demais (150% da altura da tela).** A assinatura vira pedágio, e quem rola rápido passa quase 2,5 telas sem informação nova.
3. **Três movimentos disputam a primeira tela:**
   - o brilho que varre a tábua;
   - a plaina que balança;
   - a setinha da dica que pula.

   Dois deles dizem a mesma coisa ("puxe"), e o brilho é **decoração sem verbo**, proibida pela nossa própria ficha §9.
4. **Aparas que nascem sozinhas no topo, sem ninguém aplainar**: contradiz a narrativa da oficina (apara é consequência do gesto).
5. **Cartões da galeria flutuando enquanto a pessoa tenta tocar** (alvo em movimento) e 16 animações ao mesmo tempo disputando o olhar com as próprias fotos. A bancada da oficina é parada; quem se move é a ferramenta.
6. **No rodapé do celular, duas pílulas fixas competem:** "Pausar movimento" à esquerda e "Pedir orçamento" à direita, quase do mesmo tamanho e com o mesmo peso. O botão de pausa compete com o CTA principal.
7. **Fotos repetidas em sequência.** O trilho "As linhas" usa 10 das 16 fotos que aparecem logo abaixo na "Bancada". A mesma prova aparece duas vezes seguidas e alonga a página.
8. **A galeria no celular mostra os 16 cartões de uma vez**, em duas colunas estreitas: quatro telas de fotos antes do 3D e do formulário.
9. **Final redundante.** Depois do formulário vêm "Onde a ART PINOS está", com Maps, WhatsApp, Instagram e o botão "Perguntar sobre entrega", e **de novo** "Prefere falar direto?", com WhatsApp, Instagram, "Como chegar" e o número. O rodapé repete tudo pela terceira vez. É enchimento ("enche banana").
10. **O clímax da assinatura não leva a lugar nenhum.**
    - A plaina revela a tábua em folha e escreve "Sua ideia vira madeira.", e o momento de maior desejo acaba sem um "quero uma assim".
    - No computador, os botões ficam do outro lado da tela, longe do olhar.
11. **Página de ~23 telas no celular até o fim**, com o formulário perto da 19ª.

## (c) Auditoria de conversão — a jornada de quem vem do Google

| Etapa | Hoje | Veredito |
|---|---|---|
| **Promessa em 3 s** | Título, "Estúdio de marcenaria em Fortaleza, especializado em pinus" e a tábua | ✔ claro no computador. ✘ no celular, sem CTA e sem dizer o que ela faz (móveis, tábuas, objetos); esse texto só vem depois do aplainar |
| **Prova** | Fotos reais (galeria, trilho, aparador); sem avaliações verificáveis | ✔ fotos reais. ✘ prova repetida e diluída. ✘ o Instagram real (@art_pinos, prova viva) só aparece no fim da página |
| **Clímax da assinatura** | Revela a peça real | ✘ sem CTA no momento de desejo |
| **Galeria → pedido** | O visualizador da foto tem "Quero uma peça assim", com o nome da peça na mensagem | ✔ ótimo. Manter |
| **Configurador 3D como fechamento** | "Enviar esta peça pelo WhatsApp", com a configuração completa na mensagem e o atalho para o formulário | ✔ é a melhor ferramenta de fechamento do site. ✘ pesado: deixa o celular lento justamente quando a pessoa está decidindo |
| **CTAs de WhatsApp** | Cada seção tem mensagem própria já escrita | ✔ contexto bom. ✘ no celular, nenhum CTA na primeira tela, e o flutuante fica escondido no topo |
| **Atrito "gostei" → "pedi"** | Formulário de 7 campos, só "o que você quer" obrigatório; abre o WhatsApp com o pedido escrito | ✔ baixo atrito. ✘ fica muito longe (≈19 telas no celular) |
| **Confiança** | Fortaleza/CE, WhatsApp visível, Maps, "entrega e montagem combinadas" | ✔ honesto. Sem avaliações, horário ou endereço, porque não existem fontes verificáveis; **continua assim** |

## Plano de cirurgia (prioridade)

1. **Performance:**
   - O hero vira camadas fixas movidas só com `transform`. Sai o redesenho por quadro; a tábua só é desenhada uma vez.
   - O laço de animação dorme quando nada se move.
   - As animações pausam fora da tela.
   - O 3D só redesenha quando algo muda.
   - Fotos no tamanho certo, com `srcset`.
   - `hero.webp` sem prioridade.
   - Saem o desfoque e o CSS morto.
2. **Conflitos:**
   - CTA visível desde a primeira tela no celular.
   - Aplainar mais curto.
   - Sai o brilho, saem as aparas fantasma, sai a flutuação da galeria.
   - Pausa vira um ícone discreto.
   - Galeria mostra 8 peças e o botão "Ver mais".
   - Sai a seção final redundante.
3. **Conversão:**
   - CTA no clímax ("Quero uma tábua assim", com a peça na mensagem).
   - Instagram real como prova logo na bancada.
   - Nada inventado.

## DEPOIS

(preenchido após a cirurgia — ver seção "Resultados" abaixo)

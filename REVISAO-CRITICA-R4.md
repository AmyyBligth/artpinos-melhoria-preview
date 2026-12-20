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
   - *Correção feita na cirurgia:* o botão flutuante **não** tinha animação. O `@keyframes pl` existia no CSS, mas nada o usava: era CSS morto, e saiu junto com o resto. Os vilões escondidos de verdade eram outros e estão na seção DEPOIS.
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

## DEPOIS — resultados da cirurgia

Medido ao vivo na prévia (commit `6588146`), **mesmo aparelho simulado, mesma rede e mesmo script** do ANTES.

### Números: antes × depois

| Medida (celular A17 simulado, rede 4G lenta) | ANTES | DEPOIS | Diferença |
|---|---|---|---|
| Peso total depois de rolar o site inteiro | 987 KB | **668 KB** | −32% |
| Peso das fotos | 656 KB | **336 KB** | −49% |
| Peso da primeira carga | 262 KB | **239 KB** | −9% |
| Pedidos de rede | 23 | **19** | −4 |
| Primeiro conteúdo na tela (FCP) | 1,08 s | **0,68 s** | −37% |
| Maior conteúdo na tela (LCP) | 1,08 s | **0,68 s** | −37% |
| Página carregada (load) | 1,94 s | **1,45 s** | −25% |
| Tempo de travamento na carga (TBT) | 928 ms | **458 ms** | −51% |
| Thread ocupada **parada** no topo | 100% | **1%** | o celular descansa |
| Thread ocupada **parada** na galeria | 90% | **0%** | o celular descansa |
| Thread ocupada com o 3D fora da tela | rodava sempre | **0%** | o 3D dorme |
| Aplainar: quadros por segundo | 25 fps | **59 fps** | fluido |
| Aplainar: quadros travados | 46% | **0%** | |
| Site inteiro rolado: quadros por segundo | 30 fps | **54 fps** | |
| Site inteiro rolado: quadros travados | 24% | **0%** | |
| Altura da página no celular | 19.684 px (~23 telas) | **17.915 px (~21 telas)** | −9% |

**O que ainda pesa, e por quê:**
- **O pior quadro isolado da rolagem (583 ms)** é o three.js (148 KB comprimido) sendo interpretado uma única vez, quando o 3D se aproxima. Ele acontece uma vez, não trava a rolagem depois e só existe para quem chega perto do configurador.
- **Com o 3D na tela e girando sozinho**, o teste ainda mostra a thread cheia. Isso é a renderização por software do teste, que não tem placa de vídeo. Mesmo assim, reduzi o trabalho:
  - o 3D desenha só quando algo muda;
  - girando sozinho, desenha a 30 quadros por segundo;
  - a densidade de pixels caiu de 2× para 1,5×;
  - as cotas só reescrevem o texto quando o número muda.
- **Fontes (135 KB)** são a tipografia dela (âncora) e ficam como estão.

### O que causava a lentidão, e o que foi feito

1. **A tábua do topo era redesenhada inteira a cada quadro.** Agora ela é pintada **uma vez**: tábua lisa, tábua bruta, linha de corte e risco "sua medida". O aplainar só **desliza camadas** (transform), que é o trabalho mais barato do navegador.
2. **O veio era desenhado com milhares de traços soltos e gerado duas vezes.** Agora os traços vão em lote por segmento, com o mesmo desenho. A textura de fundo é gerada com o navegador ocioso e vira um arquivo (blob) em vez de uma string gigante.
3. **O loop de animação nunca parava.** Agora existe um loop só, que **dorme** quando nada se move e acorda com a rolagem.
4. **Os 16 cartões da galeria flutuavam para sempre.** A flutuação saiu (era também um conflito, veja abaixo).
5. **O 3D renderizava em todo quadro e carregava cedo demais.** Agora:
   - ele carrega a 600 px da cena (antes eram 900 px);
   - desenha só quando a câmera ou a peça mudam;
   - **para de vez fora da tela**. Antes ele seguia pedindo quadros escondido: o observador lia o aviso errado quando chegavam vários de uma vez.
6. **Desfoque (`backdrop-filter`) em elementos fixos.** Saiu do menu no celular, do botão de pausa e das etiquetas do trilho. No lugar, um fundo escuro sólido com o mesmo tom.
7. **Fotos grandes demais para o espaço.** Cada foto ganhou versões de 480 px (cartões) e de 160 px (miniaturas do visualizador), em WebP. O navegador escolhe pelo `srcset`. A foto do clímax tem uma versão de 640 px e só carrega quando a plaina se aproxima, porque não é o que aparece primeiro.
8. **Textura SVG `feTurbulence` em todo fundo de madeira.** Saiu. A textura agora é a mesma madeira desenhada da tábua, gerada uma vez.
9. **Vilões escondidos encontrados na cirurgia:**
   - **Uma classe com nome repetido (`out`)** fazia o bloco de texto e os botões do hero, no celular, herdarem a animação de um letreiro antigo. Os botões "Solicitar orçamento / Ver o portfólio" **deslizavam para fora da tela**, na fonte errada e com contorno amarelo. Era um bug de conversão grave, já corrigido.
   - **O balanço da plaina** repintava a sombra a cada quadro. Agora a sombra mora no próprio desenho e a animação vai para a placa de vídeo. Ele balança 3 vezes quando a plaina para e descansa.
   - **Os anéis do pinus ("Sobre")** giravam na thread principal. Agora giram na placa de vídeo.
   - **O pulso do alfinete no mapa** pulsava para sempre. Agora pulsa 3 vezes quando a seção aparece.
10. **CSS morto:** cerca de 3,4 mil caracteres de regras que nada usava saíram, entre eles letreiro, selos, chips, molduras antigas, `@keyframes spin` e `pl`.

### O que foi cortado

- **A seção final "Prefere falar direto?" (`#contato`)**, que repetia WhatsApp, Instagram e Maps logo depois de "Onde a ART PINOS está". O Instagram foi para onde ele prova alguma coisa, na galeria.
- **O brilho que varria a tábua** (decoração sem verbo).
- **As aparas fantasma** que nasciam sem ninguém aplainar. Agora a apara só existe como consequência do gesto.
- **O pulo da setinha da dica.** No topo sobra **um** movimento: a plaina que balança e diz "puxe".
- **A flutuação dos cartões da galeria.**
- **Os 16 cartões de uma vez no celular.** Agora são 8, mais o botão "Ver mais N peças da bancada". Nenhuma foto foi apagada.
- **Parte do caminho do aplainar:**
  - computador: de 170% para 130% de uma tela (−24%);
  - celular: de 150% para 100% (−33%).
- **A pílula "Pausar movimento" com texto.** Virou um ícone redondo de 44 px, com o mesmo rótulo acessível, e não disputa mais com "Pedir orçamento".

### Como cada conflito foi resolvido

| # | Conflito | Solução |
|---|---|---|
| 1 | Primeira tela do celular sem botão | O botão flutuante "Pedir orçamento" aparece **desde a primeira tela** no celular |
| 2 | Aplainar longo demais | Celular de 150% para 100% de uma tela; computador de 170% para 130% |
| 3 | Três movimentos no topo | Fica só o balanço da plaina |
| 4 | Aparas fantasma | Removidas; só o gesto gera aparas |
| 5 | Cartões flutuando sob o dedo | Cartões parados |
| 6 | Duas pílulas fixas competindo | Pausa vira ícone discreto |
| 7 | Fotos repetidas em sequência | As fotos do trilho são escolha dela e ficaram. A ordem mudou: **Bancada → 3D → Linhas**, e o configurador separa as duas vitrines |
| 8 | 16 cartões no celular | 8 + "Ver mais" |
| 9 | Final redundante | Seção `#contato` removida; o rodapé e "Onde" cobrem tudo |
| 10 | Clímax sem saída | Botão **"Quero uma tábua assim →"** aparece sobre a peça revelada (WhatsApp com a peça na mensagem) |
| 11 | Página longa | −1.770 px e o formulário fica mais perto. A ordem agora é: promessa (tábua) → prova (bancada) → ferramenta (3D) → serviços |

### Mudanças de conversão (todas dentro das regras de honestidade)

1. **CTA no clímax:** quando a plaina revela a tábua em folha, aparece "Quero uma tábua assim →". Ele abre o WhatsApp com "Vi no site da ART PINOS a tábua de pinus em formato de folha e quero uma peça assim." O desejo vira conversa no mesmo segundo.
2. **"Pedir orçamento" desde a primeira tela no celular** (antes só aparecia depois de 520 px rolados).
3. **Os botões do hero no celular voltaram a funcionar de verdade** (bug do letreiro).
4. **Prova real logo depois da promessa:**
   - a galeria (peças dela) agora vem logo após o topo;
   - um botão "Mais peças no Instagram @art_pinos" leva ao perfil real dela.
5. **Ordem de venda:** promessa → prova → ferramenta (3D com preço e WhatsApp) → o que fazemos → profissionais → processo → sobre → dúvidas → orçamento → onde. O menu segue essa mesma ordem.
6. **Nada inventado:** nenhuma avaliação, horário, endereço, prazo ou número novo. Os textos, preços e modelos do configurador estão intactos.

### Âncoras conferidas (intocadas)

- **Logotipo, cores, Fraunces + Manrope, textos e voz dela.**
- **Configurador:** mesmos modelos, medidas iniciais, preços e mensagens. Mudaram só a cadência de desenho e o momento de carregar.
- **Assinatura do aplainar:**
  - funciona com rolagem, arraste da plaina, deslize na tábua e teclado;
  - mesma régua, mesma fita e mesma frase "Sua ideia vira madeira.";
  - agora a 59 fps.
- **Nota:** a numeração das cenas mudou com a nova ordem (02 Bancada, 03 Risco, 04 Linhas). A tabela de cenas da ficha `PADRAO-VERVE-§9-ART-PINOS.md` reflete a ordem da rodada 3.

### Verificação

- **Ao vivo em 390×844 e 1366×900:**
  - sem rolagem horizontal;
  - sem erros de console. No celular aparecem só avisos do driver de vídeo por software do próprio teste.
- **Acessibilidade (axe-core):** 0 violações nas duas larguras.
- **Testes funcionais, todos passando:**
  - todos os links de WhatsApp com mensagem;
  - formulário;
  - configurador (troca de modelo, mensagem e fallback sem 3D);
  - visualizador de fotos;
  - arraste da plaina por toque e por mouse;
  - deslize na tábua;
  - teclado (PageDown).


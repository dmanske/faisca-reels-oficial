---
name: faisca-reels
description: Faz um Reels (vídeo vertical 9:16) no formato de um Reels de referência que deu certo (estrutura, ritmo, cortes, tipos de tela, legendas e animações), mas com roteiro próprio sobre o assunto do usuário. Nunca copia a fala, o texto na tela nem o vídeo de outra pessoa. Desmonta a referência em cenas, escreve um roteiro novo, mostra uma prévia com abas e um esboço em vídeo sem gastar crédito, e só depois de aprovado gera a apresentadora falando (Higgsfield) e monta o vídeo (HyperFrames). Use quando o usuário digitar /faisca-reels ou disser "faz um Reels no formato desse", "quero um vídeo nesse estilo sobre o meu assunto", "usa esse Reels de referência", "faz o esboço do vídeo".
---

# Faísca Reels: um Reels no formato de uma referência, com roteiro seu

Escreva em português do Brasil, curto, sem termo técnico (a pessoa que usa não é programadora). Valem as regras de
vídeo do `CLAUDE-video.md` (transcrever antes; esboço e prévia antes de gastar crédito) e a skill `hyperframes` para
montar. Os moldes ficam em `modelos/` desta pasta.

## 0. Entender o pedido (a regra mais importante)

**Copiamos o formato, nunca o conteúdo.** Da referência vêm: quantas cenas, o tempo de cada corte, o tipo de tela de
cada momento (pessoa falando, janela do Claude, cartão, lista), o estilo da legenda e as animações. **Não vêm**: a fala,
o texto na tela, os exemplos nem o vídeo da outra pessoa. O roteiro é escrito do zero, sobre o assunto do usuário.

- Se o usuário pedir "igual" ou "copia a fala", explicar em uma linha que a skill só copia o formato e seguir assim.
- Perguntar o assunto, o público e a chamada final (o que a pessoa deve fazer no fim: comentar, mandar mensagem...).
- **Nunca publicar nada sozinho.** Quem posta é o usuário.

## 1. Desmontar a referência (sem custo)

- Se o usuário mandou um arquivo, usar o arquivo. Se mandou um link do Instagram, pedir para ele baixar o vídeo e dizer
  onde salvou (padrão: `~/Downloads/Instagram/<perfil>/`). A referência é só para estudar o formato.
- Organizar a pasta de trabalho do vídeo: `00-referencia/`, `01-roteiro/`, `02-vozes/`, `03-fotos/`, `04-esboco/`,
  `05-versoes/`, `exports/`, `LEIA-ME.md`. Projeto de trabalho em `~/Downloads/editonny/<AAAA-MM-DD>-<video>/`.
- **Transcrever a fala inteira** (Whisper local, da skill `editonny`). Com música alta o Whisper repete uma frase ou
  pula trechos: filtrar a voz (`highpass=f=120,lowpass=f=6000,afftdn=nf=-25,loudnorm`), usar
  `--condition-on-previous-text False` e, se faltar um trecho, transcrever só ele à parte.
- 1 quadro por segundo numa grade + 3 quadros em tamanho real. Anotar numa tabela, **cena por cena**: tempo de entrada e
  de saída, tipo de tela, posição da pessoa, estilo e posição da legenda, cores, animação de entrada e de saída, fecho.
- Mostrar ao usuário a tabela (só a estrutura, sem repetir a fala) e as perguntas: assunto, apresentadora (foto dele
  ou uma gerada por IA), voz, idioma.

## 2. Roteiro novo (sem custo)

- Escrever um roteiro **sobre o assunto do usuário**, com o mesmo número de cenas e quase a mesma duração de cada cena
  da referência. Frases curtas, uma ideia por cena, gancho nos 3 primeiros segundos, chamada no fim.
- Conferir que nenhuma frase do roteiro repete a fala da referência. Mostrar o roteiro e esperar o "ok".
- **Texto caprichado:** cada pedaço de legenda e cada texto na tela começa com maiúscula, termina com pontuação e é uma
  frase inteira, nunca cortada no meio ("cada cena…", "isso você…").
- Guardar em `01-roteiro/` e transformar em `cenas.json` (formato em `modelos/esboco/cenas.json`).

## 3. Prévia com abas (sem custo)

Página `modelos/conferencia/previa-conferencia.html` preenchida para este vídeo, com as abas **Enquadramento**,
**Legenda**, **Elementos**, **Som** e **Custo**. O usuário aprova **aba por aba**. Nada que gaste crédito antes do ok.

- Enquadramento: a apresentadora em 3 ou 4 alturas, em 4 momentos; cabeça e queixo inteiros em todos.
- Legenda: posição e as frases mais compridas (`modelos/conferencia/frases-longas.py`). **Nunca na emenda das duas
  metades da tela** (tampa a cabeça): colocar no painel, acima do vídeo, e fora da área que o Instagram cobre
  (`npx hyperframes check --safe-zone reels`).
- Elementos: mascote, logo, cartões e tela final, de perto, sem nada encostando.
- Som: `modelos/conferencia/medir-som.sh` (música 12 a 15 dB abaixo da voz).
- Custo: o que é local (grátis) e o que gasta crédito, com os números.

## 4. Esboço em vídeo, sem crédito (o passo que evita retrabalho)

Antes de gerar a apresentadora falando, montar um vídeo de teste com **foto parada dela (zoom lento) + voz + telas +
legendas**. Custa zero de Higgsfield e mostra o ritmo de verdade.

1. **Foto da apresentadora:** o usuário manda uma foto dele (só com autorização de quem aparece) ou gera uma com o
   Higgsfield (2 créditos por foto, mostrar o custo antes). **A mesma roupa no vídeo inteiro.**
   Sem chapéu, roupa lisa, mãos fora do quadro, como se o celular estivesse num tripé.
2. **Voz:** ElevenLabs (ver seção 5) ou a voz do próprio sistema para o esboço, só para testar o tempo. Uma voz por cena
   em `assets/audio/l1.mp3`, `l2.mp3`...
3. **Tempo por palavra:** transcrever a voz com `--word-timestamps True` e gravar `dados/palavras.json`
   (`[[{"t","s","e"}, ...], ...]`, uma lista por cena). A legenda de cada frase entra no tempo da primeira palavra dela.
4. **Gerar:** copiar `modelos/esboco/` para a pasta do projeto, pôr o `cenas.json` do usuário e rodar
   `python3 gerar.py misto A 01_misto-A.html` (formatos `misto` ou `falando`; temas `A`, `B`, `C`). O arquivo é um
   projeto do HyperFrames: abrir no estúdio e renderizar.
5. **Variações numeradas:** gerar 2 a 4 (`01_`, `02_`, `03_`...) variando formato e tema, renderizar cada uma em
   `04-esboco/` com o número no nome e deixar o usuário **escolher pelo número** ("gostei da 02").
6. Ajustar o que ele pedir **no esboço**, que é de graça. Só quando ele disser "pode gerar" se passa para a seção 5.

## 5. Gerar de verdade (gasta crédito: mostrar o custo e esperar o "ok")

**Mostrar antes:** quantos segundos de apresentadora falando, quantos créditos do Higgsfield e quantos caracteres da
ElevenLabs. Primeiro 1 trecho de teste; só depois o resto. No máximo 2 gerações ao mesmo tempo (plano de entrada).

### Voz (ElevenLabs)

- A chave fica em `~/.config/videos/elevenlabs.env` (uma linha: `ELEVENLABS_API_KEY=...`). O instalador guarda. **Nunca
  mostrar, imprimir nem copiar a chave.** Ler do arquivo só dentro do comando que chama a API. Se o arquivo não existir,
  parar e pedir ao usuário para criá-lo (`instalar/guardar-chave-elevenlabs.sh` ou `.ps1`).
- **Escolher a voz:** procurar na biblioteca da ElevenLabs as vozes **mais usadas em português**
  (`GET /v1/shared-voices?language=pt&sort=usage_character_count_1y`, escolher o gênero que combina com a apresentadora),
  adicionar 4 ou 5 do topo, gerar o mesmo trecho com cada uma, deixar o usuário ouvir e apagar as não escolhidas (o
  plano tem um número limitado de vagas de voz).
- Configuração de partida: `eleven_multilingual_v2`, estabilidade 0,5, semelhança 0,8, estilo 0,15, `speed` 1,1.
  Mostrar duas velocidades e deixar o usuário escolher.
- Usar a voz de uma pessoa real (a voz própria dela): só com autorização dela.
- Transcrever a narração final com tempo por palavra: é a base da montagem.

### Apresentadora falando (Higgsfield Wan 3.0, **480p**, 0,75 crédito por segundo)

- Padrão: Wan 3.0, 480p, 9:16. Só subir para 720p/1080p se o usuário pedir (e mostrar o custo antes).
- **Gastar menos:** a apresentadora só precisa falar nas cenas em que aparece (no formato `misto`, no começo e no fim).
  As telas do meio usam só a voz. Ex.: Reels de 40 s com ela falando 16 s = 12 créditos.
- Cortar a narração nas pausas (`silencedetect=n=-40dB:d=0.18`) em partes de até 15 s, completar com silêncio até
  segundos inteiros; medir a duração de cada parte antes de subir (o ffmpeg às vezes encurta um mp3).
- Subir com `higgsfield upload create` e gerar com `modelos/gerar-falando.sh` (foto como `--image`, trecho como
  `--audio`, `--resolution 480p`). Trocar a descrição da apresentadora pela da foto dele, **igual em todos os trechos**.
- Conferir a boca: `python3 modelos/conferir-atraso.py vN.mp4 aN.mp3` (o normal é 0 a 0,05 s) e uma grade de quadros.

- **A boca não pode mexer sem voz:** a Higgsfield recebe cada fala completada com silêncio até segundo inteiro e, nesse
  silêncio, inventa movimento de boca. A cena em que a pessoa aparece **acaba 0,15 s depois do fim da voz** (medido com
  `silencedetect`), e se a cena precisar durar mais (ex.: cartão final), o resto mostra o **quadro congelado** de boca
  fechada. Conferir com `modelos/conferencia/conferir_boca_muda.py index.html` (falha se sobrar mais de 0,2 s). Medir
  o "atraso" pelo som do vídeo da Higgsfield **não** prova a boca: o som dele é a nossa voz **esticada** (às vezes com palavra repetida ou pronúncia
  estranha). **Alinhar a boca à voz limpa:** transcrever o som do vídeo e a voz original com tempo por palavra e rodar
  `modelos/conferencia/alinhar_boca.py <n> <atraso>`, que estica/encolhe o vídeo palavra por palavra (gera
  `v<n>_k.mp4`); usar esse vídeo com a voz original. Nunca usar o som da Higgsfield no final.

### Outro caminho: apresentadora pelo Google Flow (Omni)

Serve para quem tem o Google Flow (plano do Google com créditos de IA). Nos testes, o Omni manteve o rosto da
apresentadora do começo ao fim, e as fotos de cena saem de graça (Nano Banana). A diferença: **a voz é a do próprio
vídeo** (o Omni fala o texto do prompt), não a da ElevenLabs.

- **Foto:** gerar no Flow, como imagem (0 crédito), a partir da foto aprovada da apresentadora, com a mesma roupa.
- **Um vídeo por cena:** Omni 1.2, 720p, 9:16, 1 variante, a foto como quadro de início. No prompt (em inglês), a fala
  em português marcada segundo a segundo (`0-2s: "…"`), "static camera, no cuts", "no text, no subtitles, no music".
  Custo de referência: 3 créditos por segundo em 720p (até 10 s), um terço em 360p para teste. Mostrar o custo antes.
- Quem gera é o usuário, no site do Flow: a skill entrega o prompt pronto para colar e o caminho da foto. Ele salva os
  vídeos como `T1….mp4`, `T2….mp4`… (um por cena, na ordem do `cenas.json`).
- **Preparar:** `python3 modelos/flow/prep_flow.py <pasta do esboço> <pasta dos trechos> 1.3`. Ele corta cada trecho no
  fim da fala, acelera 1,3× (o Omni fala devagar), grava `assets/video/v<n>.mp4` e `assets/audio/l<n>.mp3` e casa a
  fala com as legendas (`dados/palavras.json`). Conferir as linhas "ouvido": se a IA trocou uma palavra, aparece ali.
- Depois, igual ao caminho normal: `python3 gerar.py <formato> <tema> final`, renderizar e
  `modelos/flow/finalizar.sh <render.mp4> <final.mp4>` (volume em −14 LUFS, mede e transcreve para conferir).
- Conferir cada trecho do Flow quadro a quadro antes de usar (8 quadros por segundo): rosto igual, nada sumindo,
  boca acompanhando a fala.

**Voz de outra pessoa num vídeo que já fala** (só com a autorização dela): em vez de clonar e gerar a fala do zero
(costuma soar artificial), usar o **trocador de voz da ElevenLabs** (speech-to-speech) sobre a fala do próprio vídeo.
Ele troca só o timbre e mantém o tempo, então a boca continua certa.

## 6. Montar (HyperFrames, sem custo)

- Rodar `python3 gerar.py <formato> <tema> final 05-versoes/v01.html`: troca a foto parada pelos vídeos dela falando
  (`assets/video/v1.mp4`...), mantendo as telas, a legenda e as animações aprovadas no esboço.
- Texto na tela com pelo menos 28 px, contraste conferido. Música (se houver): trilha do tamanho do vídeo,
  12 a 15 dB abaixo da voz.
- `npx hyperframes check --safe-zone reels` sem erro e estúdio aberto para o usuário ver antes do arquivo final.

## 7. Conferir e entregar

- **Som:** render 1080×1920 a 30 fps; volume perto de **−14 LUFS com pico abaixo de −1** (`medir-som.sh ... video.mp4`).
  Se sair baixo (o HyperFrames costuma entregar uns −23 LUFS), subir com limitador:
  `ffmpeg -i v.mp4 -c:v copy -af "aresample=192000,volume=<dB>,alimiter=limit=0.79:attack=3:release=60:level=false,aresample=48000" -c:a aac -b:a 192k saida.mp4`
- **Imagem:** fotos de 5 momentos do vídeo pronto.
- **Fala:** transcrever o vídeo pronto, para ver se a narração não cortou nada.
- **Boca:** conferir o atraso.
- Dizer o que foi **medido** e o que **não deu para ouvir** (o som é medido, não ouvido).
- Guardar em `~/Downloads/Estúdio/<Tema>/<AAAA-MM Vídeo>/` com `LEIA-ME.md`, `rascunhos/` (cada versão renderizada,
  numerada), `final/`, `previas/`, `referencia/` e `material/`. Nomes com **número de referência**:
  `<Projeto>_<Vídeo>_v<NN>_<OQueMuda>.mp4` e `<Projeto>_<Vídeo>_FINAL.mp4`. Anotar no `LEIA-ME.md` os prompts usados,
  por inteiro.
- **Nunca publicar nada sozinho.** Terminar dizendo que quem posta é o usuário.

## Regras que valem o tempo todo

- Mesma roupa no vídeo inteiro, em todos os trechos de fala, a não ser que o usuário peça outra.
- Legenda e texto na tela com maiúscula, pontuação e frase inteira; legenda nunca na emenda das duas metades da tela.
- Nomes de arquivo sempre com número de referência (`01_`, `v03`).
- Mostrar o custo antes de gerar e esperar o ok. Esboço e prévia antes de qualquer crédito.
- Foto e voz de pessoa real só com a autorização dela.
- Não mexer no som (tirar, trocar ou abaixar a música) sem o usuário pedir.
- Nunca copiar fala, texto na tela nem vídeo de outra pessoa.

# Faísca Reels

**Um Reels no formato de outro que deu certo, com o seu próprio roteiro.** Uma skill do Claude Code que copia o
formato (estrutura, ritmo, cortes, telas, legendas e animações) e escreve um roteiro novo sobre o seu assunto.

> Copie o formato, não o conteúdo: a skill nunca copia a fala, o texto nem o vídeo de ninguém.

<!-- vídeo de demonstração aqui -->
> 🎬 Vídeo de demonstração: em breve.

<p align="center"><img src="assets/faisca.svg" alt="Faísca, o mascote" width="120"></p>

[English version](README.en.md)

## Instalar em 1 comando

Se você já tem o Claude Code:

```bash
npx skills add dmanske/faisca-reels-oficial
```

Depois abra o Claude Code e digite `/faisca-reels`.

## Instalar completo (Mac ou Windows)

Para quem está começando do zero (instala Claude Code, ffmpeg, Higgsfield, HyperFrames, editonny e a skill):

1. Baixe este repositório: botão verde **Code**, **Download ZIP**, e coloque a pasta em **Documentos**
   (ou `gh repo clone dmanske/faisca-reels-oficial ~/Documents/faisca-reels-oficial`).
2. **Mac:** abra o Terminal, entre na pasta e rode `bash instalar/instalar-mac.sh`. Guia: [instalar/INSTALAR-MAC.md](instalar/INSTALAR-MAC.md).
3. **Windows:** `powershell -ExecutionPolicy Bypass -File instalar\instalar-windows.ps1`. Guia (parte do Windows não testada): [instalar/INSTALAR-WINDOWS.md](instalar/INSTALAR-WINDOWS.md).
4. Entre nas suas contas uma vez: `claude`, `higgsfield auth login` e guarde a chave da ElevenLabs com
   `instalar/guardar-chave-elevenlabs.sh` (ou `.ps1`). A chave fica só no seu computador.

Passo a passo para leigos: [docs/COMO-USAR.md](docs/COMO-USAR.md).

## Como usar (frases prontas)

```text
/faisca-reels
Faz um Reels no formato deste: ~/Downloads/Instagram/<perfil>/<arquivo>.mp4, com roteiro novo sobre a minha confeitaria.
Faz a prévia antes de gastar crédito.
Mostra o esboço sem crédito, com variações numeradas.
Gostei da 02.
Mostra quanto vai custar.
Pode gerar.
```

O caminho, em seis etapas:

1. **Desmonta** a referência em cenas (tempo de cada corte, tipo de tela, legenda).
2. **Escreve um roteiro novo** sobre o seu assunto.
3. **Prévia com abas** (Enquadramento, Legenda, Elementos, Som, Custo), aprovada aba por aba.
4. **Esboço em vídeo sem crédito**: foto parada da apresentadora com zoom lento, voz, telas e legendas. Vem em
   variações numeradas (`01_`, `02_`) para você escolher.
5. Só depois: **gera a apresentadora falando** (Higgsfield Wan 3.0, 480p) e **monta** (HyperFrames).
6. **Confere** (fotos, som perto de −14 LUFS com pico abaixo de −1, música 12 a 15 dB abaixo da voz, transcrição do
   vídeo pronto) e entrega.

## Quanto custa

Os preços mudam: confira no site de cada serviço.

- **Higgsfield** (apresentadora falando, Wan 3.0 em 480p): cerca de **0,75 crédito por segundo**. Exemplo: um Reels de
  40 s com ela falando só no começo e no fim (uns 16 s) custa **cerca de 12 créditos**. A foto dela, uns 2 créditos.
- **Google Flow** (outro caminho para a apresentadora, Omni 1.2): uns **3 créditos por segundo** em 720p, um terço em
  360p; as fotos saem de graça. A voz é a do próprio vídeo.
- **ElevenLabs** (voz): conta em caracteres. Um Reels de 40 s tem uns **650 caracteres**.
- **Claude Code:** o seu plano do Claude.
- **O resto é local e grátis:** transcrever, desmontar, esboço, prévia, conferir som, montar e legendar.

A skill sempre mostra o custo antes de gerar e espera o seu "ok".

## O que ela faz e o que não faz

Faz:
- Desmonta o formato de uma referência e monta o seu vídeo no mesmo ritmo.
- Escreve um roteiro novo sobre o seu assunto.
- Mostra prévia e esboço antes de gastar crédito.
- Usa a mesma roupa da apresentadora no vídeo inteiro; legenda e texto com maiúscula, pontuação e frase inteira.
- Confere o som e a sincronia da boca.

Não faz:
- **Não copia a fala, o texto na tela nem o vídeo de ninguém.** A referência serve só para estudar o formato.
- **Não publica sozinha.** Quem posta é você.
- Não usa foto nem voz de uma pessoa real sem a autorização dela.
- Não mostra nem guarda as suas chaves em lugar nenhum além do seu computador.

## Requisitos

- Mac (testado) ou Windows (não testado), internet e uns 10 GB livres.
- Claude Code (plano que o inclui), conta no [Higgsfield](https://higgsfield.ai) e no [ElevenLabs](https://elevenlabs.io).
- ffmpeg, Node 22 ou mais novo e Python 3 (o instalador cuida disso).
- Skills de terceiros que o instalador baixa: `editonny`, `hyperframes` e `higgsfield-*`.
- Uma voz: na ElevenLabs, escolha uma das mais usadas em português na biblioteca de vozes.

## O que tem aqui

| Pasta | Para quê |
| --- | --- |
| `skills/faisca-reels/` | a skill (`SKILL.md`) e os moldes (`modelos/`: gerador de esboço, conferência de som e legenda, geração da fala e `flow/`, para os vídeos do Google Flow) |
| `CLAUDE-video.md` | regras de vídeo que o Claude passa a seguir |
| `instalar/` | instaladores e guias para Mac e Windows |
| `docs/COMO-USAR.md` | guia para quem não programa |
| `assets/faisca.svg` | o mascote |

## Créditos

Feito por Daniel Manske. Usa as skills `editonny`, `hyperframes` e `higgsfield-*`, de seus autores.

## Licença

[MIT](LICENSE).

# Faísca Reels: tutorial do zero

Com a skill Faísca Reels, o Claude faz um Reels no formato de outro que deu certo, com um roteiro novo sobre o seu
assunto. Este guia é para quem ainda não tem nada instalado: em uns 40 minutos você instala tudo e faz o primeiro vídeo.

## 1. O que é

Você viu um Reels que bombou e quer um igual sobre o seu negócio. Você entrega o vídeo de referência e diz o seu
assunto. O Claude estuda o formato e monta um vídeo novo, com uma apresentadora feita por IA falando o seu roteiro.

| O que a skill copia da referência | O que ela nunca copia |
| --- | --- |
| Quantas cenas, quanto dura cada corte | A fala da outra pessoa |
| O tipo de tela de cada momento (pessoa falando, janela, cartão, lista) | O texto que aparece na tela |
| O jeito da legenda e as animações | O vídeo em si |

O roteiro é escrito do zero. Antes de gastar qualquer crédito, você vê uma prévia e um esboço do vídeo e aprova. Quem
posta é você: o Claude nunca publica nada.

## 2. O que você precisa

Um computador (Mac testado; Windows ainda não testado), internet e uns 10 GB livres. E estas contas:

| Conta | Para quê | Quanto custa (aproximado) |
| --- | --- | --- |
| [Claude](https://claude.ai) | É quem faz o trabalho (o Claude Code) | Um plano que inclua o Claude Code |
| [Higgsfield](https://higgsfield.ai) | A apresentadora falando | Uns 0,75 crédito por segundo; um Reels de 40 s com ela falando 16 s gasta uns 12 créditos. A foto dela, uns 2 |
| [ElevenLabs](https://elevenlabs.io) | A voz | Conta em letras: um Reels de 40 s tem uns 650 caracteres |
| [Google Flow](https://labs.google/flow) (opcional) | Outro jeito de fazer a apresentadora | Uns 3 créditos por segundo em 720p; as fotos saem de graça |

Transcrever, desmontar a referência, o esboço, conferir o som, montar e legendar acontece no seu computador e não custa
nada. Os preços mudam: confira no site de cada serviço. A skill sempre mostra o custo antes e espera o seu "ok".

## 3. Instalar no Mac

Leva de 20 a 40 minutos, quase tudo esperando. Você só cola comandos.

1. **Baixe a skill.** Nesta página do GitHub, clique no botão verde **Code** e depois em **Download ZIP**. Abra o ZIP e
   coloque a pasta em **Documentos**, com o nome `faisca-reels-oficial`.
2. **Abra o Terminal.** Aperte Command + barra de espaço, digite Terminal e aperte Enter. É uma janela onde você cola
   ordens para o computador.
3. **Entre na pasta.** Cole e aperte Enter:

   ```
   cd ~/Documents/faisca-reels-oficial
   ```
4. **Rode o instalador.** Cole e aperte Enter:

   ```
   bash instalar/instalar-mac.sh
   ```

   Vão passar muitas linhas, é normal. Se pedir a senha do Mac, digite (as letras não aparecem) e aperte Enter. Se abrir
   uma janela pedindo as "ferramentas de linha de comando", clique em Instalar e depois rode o comando de novo.
5. **Confira o resumo.** No fim aparece uma lista. Tudo com ✅ deu certo. Se tiver ❌, ao lado está o que fazer; faça e
   rode o instalador de novo (é seguro, ele só instala o que falta).
6. **Feche e abra o Terminal** e entre na pasta de novo (passo 3).
7. **Entre nas contas, uma vez só:**
   - Claude: digite `claude` e entre com a sua conta no navegador. Para sair, `/exit`.
   - Higgsfield: `higgsfield auth login`.
   - ElevenLabs: no site, menu do perfil, **API Keys**, crie uma chave e copie. No Terminal:
     `bash instalar/guardar-chave-elevenlabs.sh` e cole a chave. Ela fica só no seu computador.

Já tem o Claude Code? Basta um comando: `npx skills add dmanske/faisca-reels-oficial`.

Guia com mais detalhe: [INSTALAR-MAC.md](../instalar/INSTALAR-MAC.md).

## 4. Instalar no Windows

Aviso: a skill foi feita no Mac e a parte do Windows ainda não foi testada num computador de verdade. A parte que
transcreve vídeo pode falhar; se falhar, o guia completo mostra um segundo caminho (WSL, o "Linux dentro do Windows").

1. Baixe a pasta como no Mac (botão verde **Code**, **Download ZIP**) e coloque em **Documentos**, com o nome
   `faisca-reels-oficial`.
2. Clique em **Iniciar**, digite **PowerShell** e abra.
3. Entre na pasta (cole com o botão direito e aperte Enter):

   ```
   cd $HOME\Documents\faisca-reels-oficial
   ```
4. Rode o instalador:

   ```
   powershell -ExecutionPolicy Bypass -File instalar\instalar-windows.ps1
   ```

   Se o Windows perguntar "Deseja permitir que este aplicativo faça alterações?", clique em **Sim**.
5. No fim aparece o **Resumo**: `OK` em verde deu certo; `FALTOU` em vermelho mostra o que fazer ao lado. Rodar de novo
   é seguro.
6. Feche e abra o PowerShell e entre nas contas: `claude`, `higgsfield auth login` e a chave da ElevenLabs com
   `powershell -ExecutionPolicy Bypass -File instalar\guardar-chave-elevenlabs.ps1`.

Guia completo: [INSTALAR-WINDOWS.md](../instalar/INSTALAR-WINDOWS.md).

## 5. Fazer o primeiro vídeo

Antes, baixe o Reels que você quer usar de modelo (o Claude não baixa do Instagram sozinho) e salve em
`Downloads/Instagram/<nome do perfil>/`. Depois abra o Terminal, entre na pasta (`cd ~/Documents/faisca-reels-oficial`),
digite `claude` e converse como no WhatsApp.

1. **Você pede:** `/faisca-reels` e o seu assunto, com o caminho do vídeo de referência.
2. **O Claude desmonta a referência:** transcreve a fala e mede cada corte, tela e legenda. Grátis.
3. **Roteiro novo** sobre o seu assunto, no mesmo ritmo. Você aprova.
4. **Prévia no navegador**, com abas: Enquadramento, Legenda, Elementos, Som e Custo. Você aprova aba por aba.
5. **Esboço em vídeo, sem crédito:** foto parada da apresentadora com a voz, as telas e as legendas, em versões
   numeradas (01, 02…) para você escolher.
6. **Custo:** ele diz quantos créditos vai gastar. Só segue com o seu "ok".
7. **Geração:** a voz e a apresentadora falando. Leva alguns minutos.
8. **Montagem e conferência:** junta tudo, mede o som, tira fotos de 5 momentos e transcreve o vídeo pronto para
   conferir.
9. **Vídeo final** em `Downloads/Estúdio/<Tema>/<Ano-mês Nome do vídeo>/`. Se aprovar, ele guarda como `..._FINAL.mp4`
   na pasta `final`.

Quem posta é você. Para sair do Claude, `/exit`; para começar outra conversa, `/clear`.

## 6. Frases prontas

Copie e troque o que está entre `< >`. Você também pode escrever do seu jeito.

| O que você quer | O que escrever |
| --- | --- |
| Começar um vídeo | `/faisca-reels Faz um Reels no formato deste: ~/Downloads/Instagram/<perfil>/<arquivo>.mp4, com roteiro novo sobre <meu assunto>.` |
| Ver antes de gastar | `Faz a prévia antes de gastar crédito.` |
| Ver o esboço | `Mostra o esboço sem crédito, com variações numeradas.` |
| Escolher | `Gostei da 02.` |
| Saber o preço | `Mostra quanto vai custar.` |
| Mandar gerar | `Pode gerar.` |
| Pedir mudança | `Deixa a legenda mais embaixo.` |
| Mexer na música | `Tira a música.` ou `Abaixa a música.` |
| Fechar | `Renderiza a versão final.` |
| Não sabe por onde começar | `Quero fazer um vídeo e não sei por onde começar. Me faz perguntas, uma de cada vez.` |

## 7. Outro caminho: Google Flow

Se você tem um plano do Google com créditos de IA, dá para fazer a apresentadora no Google Flow em vez da Higgsfield. Nos
nossos testes, o rosto ficou igual do começo ao fim e as fotos saíram de graça. A voz, nesse caso, é a do próprio vídeo.

1. Peça: `Quero fazer a apresentadora pelo Google Flow.`
2. O Claude te passa um texto pronto (o prompt) e qual foto usar em cada cena.
3. Você cola no site do Flow, gera e salva os vídeos como `T1`, `T2`… (um por cena).
4. Avise o Claude. Ele confere cada vídeo, acerta o ritmo da fala e monta o Reels.

Custo de referência: uns 3 créditos por segundo em 720p; em 360p, um terço disso (bom para teste).

## 8. Quando der problema

| Aconteceu | O que fazer |
| --- | --- |
| "Comando não encontrado" | Feche e abra o Terminal. Se continuar, rode o instalador de novo. |
| Acabou o crédito | Compre mais no site do serviço e diga `Continua de onde parou.` (ele não refaz o que já está pronto). |
| Erro de login | Higgsfield: `higgsfield auth login`. Claude: digite `claude` e entre de novo. ElevenLabs: crie outra chave e guarde de novo. |
| Boca fora do ritmo da voz | `A boca está fora de sincronia, confere e corrige.` |
| Música alta demais | `A música está alta, deixa 14 dB abaixo da voz e mede de novo.` |
| Legenda em cima do rosto | `Sobe a legenda, longe do rosto.` |
| A conversa ficou confusa | Digite `/clear` e diga qual é o vídeo; o Claude continua pelo arquivo `LEIA-ME.md` da pasta dele. |

Tudo, com mais detalhe: [Como usar](COMO-USAR.md). Quem fez cada ferramenta usada: seção "Créditos" do
[README](../README.md#créditos).

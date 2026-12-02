# Como usar

Este guia mostra como fazer um vídeo, passo a passo. Leia uma vez inteiro e depois use como consulta.

## 1. Abrir o Claude na pasta certa

1. Abra o Terminal (Mac) ou o PowerShell (Windows). Se não lembra como, veja o arquivo de instalar do seu computador.
2. Entre na pasta de trabalho. Copie, cole e aperte Enter:

   ```
   cd ~/Documents/faisca-reels-oficial
   ```

   No Windows, use `cd $HOME\Documents\faisca-reels-oficial`.
3. Digite `claude` e aperte Enter.
4. Espere aparecer uma caixa para você escrever. Agora é só conversar, como numa mensagem de WhatsApp.

Para sair, digite `/exit`. Para começar uma conversa nova, digite `/clear`.

## 2. Frases prontas

Copie e cole, trocando o que está entre `< >`.

| O que você quer | O que escrever |
| --- | --- |
| Fazer um Reels no formato de outro | `Faz um Reels no formato deste: <arquivo>, mas com roteiro novo sobre <meu assunto>.` |
| Ver antes de gastar | `Faz a prévia antes de gastar crédito.` |
| Saber o preço | `Mostra quanto vai custar.` |
| Escolher uma opção | `Gostei da opção B.` |
| Pedir mudança | `Deixa a legenda mais embaixo.` ou `Troca a cor para azul.` |
| Tirar a música | `Tira a música.` |
| Abaixar a música | `Abaixa a música.` |
| Fechar o vídeo | `Renderiza a versão final.` |
| Entender o que ele fez | `Me explica o que você fez, em palavras simples.` |
| Voltar atrás | `Volta para a versão anterior.` |

Você pode escrever do seu jeito. Se o Claude não entender, ele pergunta.

## 3. Como pegar um Reels de referência

O Claude não baixa vídeo do Instagram sozinho. Você baixa e diz onde salvou.

1. Abra o Reels no Instagram pelo computador (instagram.com).
2. Use um programa ou extensão de baixar vídeos do Instagram que você confie. Salve o arquivo na pasta
   `Downloads/Instagram/<nome do perfil>/`.
3. No Claude, escreva: `Faz um Reels no formato deste: ~/Downloads/Instagram/<perfil>/<arquivo>.mp4, com roteiro novo sobre <meu assunto>.`
4. Guarde também o texto da legenda do post, se quiser. Ajuda o Claude a entender o assunto.

**O que a skill copia e o que não copia.** Ela copia o **formato**: quantas cenas, quanto dura cada corte, que tipo de
tela entra em cada momento, como é a legenda e as animações. Ela **nunca** copia a fala, o texto na tela nem o vídeo de
outra pessoa: o roteiro é escrito do zero, sobre o seu assunto. Se for usar o vídeo de alguém como referência, é só
para estudar o formato. Postar o vídeo dos outros não pode.

## 4. O que acontece em cada etapa

1. **Você pede.** Escreve o seu assunto e manda a referência.
2. **O Claude desmonta a referência.** Ele transcreve a fala e olha o vídeo quadro a quadro: tempo de cada corte, tipo
   de tela, legenda. Isso não gasta crédito.
3. **Roteiro novo.** Ele escreve um roteiro seu, sobre o seu assunto, no mesmo ritmo, e mostra para você aprovar.
4. **Prévia no navegador.** Ele abre uma página com abas: **Enquadramento**, **Legenda**, **Elementos**, **Som** e
   **Custo**. Nada foi gerado ainda, é só um desenho de como vai ficar. Você aprova aba por aba.
5. **Esboço em vídeo, sem crédito.** Ele monta um vídeo de teste com uma foto parada da apresentadora (com um zoom
   lento), a voz, as telas e as legendas. Pode vir em variações numeradas (`01_`, `02_`) para você escolher.
6. **Custo.** Só depois do esboço aprovado ele diz quantos créditos da Higgsfield e quantos caracteres da ElevenLabs
   vai gastar. Diga "ok" só se estiver de acordo.
7. **Geração.** Ele cria a voz (você ouve) e a apresentadora falando na Higgsfield. Pode demorar vários minutos.
8. **Montagem.** Ele junta tudo: apresentadora, voz, música, telas animadas e legenda.
9. **Conferência.** Ele mede o som, tira fotos de 5 momentos, transcreve o vídeo pronto e confere se a boca está
   sincronizada.
10. **Vídeo final.** Ele salva em `Downloads/Estúdio/<Tema>/<Ano-mês Nome do vídeo>/` e abre para você ver.
    Se aprovar, ele guarda como `..._FINAL.mp4` na pasta `final`.

Quem publica é você. O Claude nunca posta nada.

## 5. Quanto custa um vídeo típico

Os preços mudam; confira no site de cada serviço.

- Higgsfield (Wan 3.0, 480p): **uns 0,75 crédito por segundo** de apresentadora falando. Exemplo: um Reels de 40
  segundos com ela falando só no começo e no fim (uns 16 s) gasta **uns 12 créditos**. Com ela falando o vídeo todo,
  uns 30. A foto dela custa uns 2 créditos.
- Google Flow (se preferir fazer a apresentadora lá): uns 3 créditos por segundo em 720p; as fotos são de graça. A
  skill te passa o prompt pronto e você gera no site do Flow.
- ElevenLabs: os caracteres do texto falado (um Reels de 40 segundos tem uns 650 caracteres), mais a música, se ela for
  gerada lá.
- Tudo o mais (transcrever, o esboço, conferir, montar, legendar) é feito no seu computador e **não custa nada**.

Se errar uma parte, refazer só aquele trecho custa bem menos que o vídeo todo. Por isso a prévia e o esboço vêm antes.

Para ver quantos créditos você tem: peça `Quantos créditos eu tenho na Higgsfield?`.

## 6. Pastas

- Vídeos prontos: `Downloads/Estúdio/<Tema>/<Ano-mês Nome do vídeo>/final/`
- Versões de teste: na pasta `rascunhos/` do mesmo vídeo.
- Fotos de modelos de IA, pessoas e mascotes que você quer reaproveitar: `Downloads/Estúdio/_Acervo/`
- Projetos de trabalho (arquivos grandes): `Downloads/editonny/`

## 7. Atualizar a skill (opcional)

Quando houver novidade, você pode baixar o ZIP de novo (veja o `README.md`). Ou, de uma vez por todas:

```
gh auth login
gh repo clone dmanske/faisca-reels-oficial ~/Documents/faisca-reels-oficial-git
```

Depois, para pegar novidades: `cd ~/Documents/faisca-reels-oficial-git && git pull`, e rode o instalador de novo
(`bash instalar/instalar-mac.sh` no Mac).

## 8. Problemas comuns

**Acabou o crédito (Higgsfield ou ElevenLabs).**
Aparece uma mensagem de "créditos insuficientes". Entre no site do serviço, veja o saldo e compre mais créditos ou
mude de plano. Depois diga ao Claude: `Continua de onde parou.` Ele não refaz o que já está pronto.

**Erro de login ("session expired", "not authenticated").**
O login venceu. Higgsfield: digite `higgsfield auth login` no Terminal. Claude: digite `claude` e entre de novo.
ElevenLabs: crie uma chave nova no site e rode `bash instalar/guardar-chave-elevenlabs.sh`.

**"Comando não encontrado".**
Feche o Terminal e abra de novo. Se continuar, rode o instalador outra vez.

**O vídeo está com a boca atrasada (a voz sai antes ou depois do movimento).**
Escreva: `A boca está fora de sincronia, confere o atraso e corrige.` O Claude mede o atraso (o normal é de 0 a 0,05
segundo) e refaz só o trecho que estiver errado.

**A música está alta e atrapalha a voz.**
Escreva: `A música está alta, deixa 14 dB abaixo da voz e mede de novo.` O certo é a música de 12 a 15 dB abaixo da
voz. O Claude mede e ajusta.

**A roupa mudou de um trecho para outro.**
Escreva: `Refaz os trechos com a mesma foto, a mesma roupa.` O Claude sempre deve usar a mesma foto. Se aconteceu, peça
o custo do conserto antes.

**A legenda está em cima do rosto.**
Escreva: `Sobe a legenda para o painel acima do vídeo, longe do rosto.`

**O vídeo ficou baixo no celular.**
Escreva: `Sobe o volume do vídeo final para perto de menos 14 LUFS, com o pico abaixo de menos 1.`

**A conversa ficou lenta ou confusa.**
Digite `/clear` para começar uma conversa nova. Diga qual é o vídeo (a pasta), e o Claude continua do arquivo
`LEIA-ME.md` que está nela.

**Não sei o que pedir.**
Escreva: `Quero fazer um vídeo e não sei por onde começar. Me faz perguntas, uma de cada vez.`

## 9. Combinados que o Claude segue (para você saber)

- Mostra o custo antes de gastar.
- Faz a prévia antes de gerar.
- Usa a mesma roupa do começo ao fim.
- Nunca publica sozinho.
- Nunca mostra as suas chaves.
- Fala em português simples.

# LChat

[English](README.md) · [Español](README.es.md) · **Português**

O chat da Twitch por cima dos seus jogos. Digite o nome de um canal (Twitch, YouTube, Kick ou TikTok), clique em **Conectar** e o chat aparece por cima de tudo na tela, inclusive de jogos em tela cheia sem borda, como o Valorant. Os cliques do mouse passam direto para o jogo.

Dá pra ler o chat sem tirar o olho do jogo e sem segundo monitor. App irmão do [LLyrics](https://github.com/Luezion/LLyrics).

![Visuais prontos](docs/previa.png)

## Baixar

1. Entre em [**Releases**](https://github.com/Luezion/LChat/releases/latest) e baixe `LChat-windows.zip`.
2. Extraia o zip inteiro numa pasta sua (ex.: `Documentos\LChat`). Evite "Arquivos de Programas": lá o app não consegue se atualizar sozinho.
3. Dê dois cliques em `LChat.exe`. Se aparecer "O Windows protegeu o computador", clique em **Mais informações › Executar assim mesmo** (o app não tem assinatura paga).
4. Digite o canal (ex.: `gaules` ou `https://twitch.tv/gaules`) e clique em **Conectar**.

Não precisa fazer login: o app só **lê** o chat.

## O que ele faz

- **Twitch, YouTube, Kick e TikTok** ao mesmo tempo, com o ícone da plataforma do lado de cada mensagem (dá para usar suas próprias imagens).
- **5 layouts**: lista clássica, bolhas, rolagem lateral (estilo niconico), posição aleatória e destaque (só a última mensagem, grande).
- **"Deixar o centro da tela livre"** pra jogo de tiro: nada passa por cima da mira.
- **Emotes** da Twitch, 7TV, BetterTTV e FrankerFaceZ, inclusive os animados.
- **Insígnias** de streamer, mod, VIP e sub, e a cor do nome de cada pessoa.
- **Destaque** para sub, presente, raid, anúncio e mensagens que citam o streamer.
- **Filtros**: esconder bots, `!comandos`, links e palavras bloqueadas; mostrar só subs/VIPs/mods.
- Mensagens apagadas pela moderação (e timeout/ban) **somem da tela na hora**.
- Fontes, degradê, arco-íris, contorno, brilho, sombra, fundo em faixa/bolha/painel, animações de entrada e saída, prévia ao vivo.
- **Meus estilos**: salve seus visuais e compartilhe como código de texto (`LCH1-…`).
- Atualiza sozinho: quando sai versão nova, aparece uma janela perguntando se você quer atualizar.
- English, Español e Português.

![Rolagem lateral e posição aleatória](docs/layouts.png)

## Mostrar o chat na live (OBS)

1. No LChat: **Configurações › Live (OBS)** › **Copiar link** (isso já liga o envio).
2. No OBS: **Fontes › + › Navegador**, cole o link em **URL** e use a largura e a altura da sua tela (ex.: 1920 × 1080).
3. Botão direito na fonte › **Transformar › Ajustar à tela**, e deixe ela acima do jogo. O chat aparece no mesmo lugar da sua tela.

Quem assiste vê o chat com o mesmo visual da sua tela. Tudo roda no seu PC (`localhost`): sem conta, nada vai para a internet. Dá também para deixar o chat **só na live**.

## Atalhos (dá pra trocar em Configurações › Atalhos)

| Atalho | O que faz |
|---|---|
| `Ctrl+Alt+C` | mostra/esconde o chat |
| `Ctrl+Alt+M` | modo mover: arraste a caixa do chat e mude o tamanho pelo canto; aperte de novo para terminar |
| `Ctrl+Alt+S` | configurações |

Eles usam Ctrl+Alt para não bater com os do LLyrics (Ctrl+Shift).

## É seguro com anticheat?

O LChat não lê a memória do jogo, não injeta nada e não captura a tela. É só uma janela transparente que fica por cima e deixa o clique passar, o mesmo tipo de coisa que o Discord e o OBS fazem. Use o jogo em **tela cheia sem borda (janela)**: em tela cheia exclusiva nenhum overlay consegue aparecer por cima.

---

Sem vínculo oficial com a Twitch. Fontes sob a SIL Open Font License (veja `fonts/`).

# Fila inteligente+ · addon de opções para o Azul Groove Music

Addon do tipo `fila`: **não roda programa próprio**. Ele só traz opções para a fila inteligente, e o app usa os seus **outros addons** (os que buscam e baixam músicas) para executá-las.

> Precisa do Azul Groove Music com suporte ao tipo `fila` (projeto 1.10.0 com a alteração da fila inteligente+) e de pelo menos um addon de música ligado (que busque e baixe; para "ouvir sem baixar", que busque e abra o áudio).

## O que ele faz
- **Baixar em lote**: de tempos em tempos baixa de uma vez 10, 25, 50 ou 100 músicas novas pelo seu gosto (seus artistas e estilos favoritos viram termos de busca). Elas vão para a pasta `Audio\Automatico`, aparecem em ★ Músicas automáticas e **não entram na fila sozinhas**. Intervalo: 30 min, 1 h, 2 h, 6 h ou 12 h; o primeiro lote começa uns 2 minutos depois de abrir o app.
- **Pré-carregar na fila**: mantém de 1 a 8 músicas novas já preparadas na frente da fila, repostas a cada troca de faixa.
  - *Baixar antes*: a música é baixada e toca do computador.
  - *Ouvir sem baixar*: o app só deixa o endereço do áudio pronto e a faixa abre na hora, pela internet.
- **Limite de músicas automáticas** (50 a 500) e **máximo de músicas por artista** em cada rodada, para variar.
- Pula o que você já tem, o que a fila inteligente já sugeriu, artistas e músicas bloqueados, vinhetas de menos de 45 s e mixes de mais de 10 min.

Padrões: lote de 25 a cada 1 hora, pré-carregar 2 baixando antes, limite de 200, 2 por artista. Para desligar, escolha **Desligado** em "Baixar em lote" e/ou "Pré-carregar na fila".

## Capa
O manifest traz uma capa (campo `capa`) que aparece no cartão do addon em Configurações → Addons. Para usar outra foto, converta a imagem para base64 e cole no campo (veja **Capa do addon** no `ADDONS.md`).

## Instalar
1. Abra o `manifest.json` no Bloco de Notas e copie tudo (Ctrl+A, Ctrl+C).
2. No app: Configurações → **Addons** → cole na caixa → **Instalar** → confirme (ou use **Abrir arquivo…**).
3. Ajuste as opções no cartão do addon, em Configurações → Addons. A escolha vale na hora.

A fila inteligente precisa estar ligada (Configurações → Fila inteligente). Para remover, use **Remover** no cartão do addon (as músicas já baixadas continuam na biblioteca).

## Aviso
O lote e o pré-carregamento baixam músicas pelos seus outros addons: baixe só o que você tem direito de baixar. O addon não envia nada a ninguém além dos termos de busca que o app manda aos seus addons de música.

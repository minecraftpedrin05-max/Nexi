# Nexia — pasta pra usar no Godot

Isso aqui é um `index.html` sozinho — sem build, sem npm, sem nada. Abre em qualquer navegador ou WebView que já funciona.

## Como testar rapidinho
Abre o `index.html` direto no Chrome do celular ou do PC. Funciona igual ao chat que testamos aqui.

## Como usar dentro do Godot
O Godot não tem uma WebView nativa embutida no motor. As opções mais usadas:

1. **Addon de WebView** (mais direto): procura por "Godot WebView" na Asset Library — tem addons pra Android que abrem uma `WebView` nativa dentro da cena e carregam esse `index.html` (bota ele em `res://nexia/index.html` ou serve local).
2. **Export HTML5 separado**: se o app final também for rodar no navegador (não só Android/iOS), dá pra exportar o jogo em HTML5 e colocar esse `index.html` como uma página/iframe dentro do seu próprio launcher web.
3. **Servidor local + WebView do sistema**: sobe um servidor local simples (ex: um `http.server` do Python rodando junto do app) servindo essa pasta, e abre a URL local numa WebView ou no navegador padrão via `OS.shell_open("http://localhost:porta")`.

## Sobre a IA local (Nexia)
- Modelo: `Qwen2.5-0.5B-Instruct`, baixado uma vez (~300MB) e rodando 100% no aparelho via `transformers.js`. Nenhuma chave de API, nenhum servidor pago.
- Precisa de internet **só na primeira vez**, pra baixar o modelo. Depois disso, o navegador guarda em cache.
- É um modelo pequeno — mais fraco que IAs grandes tipo Claude/GPT. Às vezes erra o formato de gerar pasta, às vezes o português sai torto. É a troca que vc pediu pra não depender de API nenhuma.

## Sobre "instalar de verdade"
- Em navegador **desktop moderno** (Chrome/Edge), o botão de instalar pasta pede uma pasta real no dispositivo (File System Access API) e grava os arquivos lá de verdade.
- Em **Android/Termux**, a maioria dos navegadores ainda não libera essa API — nesse caso ele cai pro modo alternativo: baixa cada arquivo separado pro Downloads. Isso é uma limitação de sandbox do navegador mobile, não um bug do Nexia.

## Se der erro carregando a IA
O app mostra a mensagem de erro completa em vermelho no topo, com botão "Tentar de novo". Se continuar dando erro, copia o texto vermelho e me manda — ele já vem com o motivo real (falha de download da lib, falha de carregar o modelo, etc).

# 💣 Campo Minado Clássico

O clássico jogo de Campo Minado do Windows, feito para jogar no celular e no computador.

## Como jogar

- **Toque** numa casa para revelar o que tem embaixo
- **Toque longo** (ou Modo Bandeira) para marcar onde você acha que tem uma mina
- Os números mostram quantas minas tem nas casas vizinhas
- O primeiro toque é sempre seguro
- Revele todas as casas sem mina para vencer

## Dificuldades

| Nível | Tabuleiro | Minas |
|-------|-----------|-------|
| Fácil | 9 × 9 | 10 |
| Médio | 16 × 16 | 40 |
| Difícil | 16 × 30 | 99 |
| Personalizado | você escolhe | você escolhe |

## Recursos

- Visual clássico do Windows, com contadores de LED e o rostinho amarelo
- Abertura em cascata das casas vazias
- Atalho para abrir as vizinhas clicando num número
- Sons, estatísticas da sessão e modo escuro automático

## Jogar

Abra o arquivo `index.html` no navegador, ou jogue direto pelo link do projeto.

## 📱 PWA — instala como aplicativo

O jogo é um PWA: dá para instalar na tela inicial do celular e jogar até sem internet.

- `manifest.webmanifest` — nome, ícones e cores do aplicativo
- `sw.js` — service worker que guarda o jogo em cache para jogar offline
- Para instalar no celular: abra o jogo no navegador e toque em "Adicionar à tela de início"

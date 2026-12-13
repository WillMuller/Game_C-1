# 💣 Campo Minado Clássico

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**▶️ Jogue agora:** https://willmuller.github.io/Game_C-1/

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

Jogue direto pelo link acima ou abra o arquivo `index.html` no navegador — não precisa instalar nada.

## 🎮 Controles

- **Celular:** toque para revelar, toque longo ou Modo Bandeira para marcar mina
- **Computador:** clique esquerdo revela, clique direito marca bandeira; clique num número já revelado para abrir as vizinhas de uma vez (chord)

## 📱 PWA — instala como aplicativo

O jogo é um PWA: dá para instalar na tela inicial do celular e jogar até sem internet.

- `manifest.webmanifest` — nome, ícones e cores do aplicativo
- `sw.js` — service worker que guarda o jogo em cache para jogar offline
- Para instalar no celular: abra o jogo no navegador e toque em "Adicionar à tela de início"

## 👤 Autor

**Willian Muller** — [@WillMuller](https://github.com/WillMuller)

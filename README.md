# Jogos de Bolso

Base para desenvolver um jogo 2D com TypeScript, Phaser e Vite. A IA ajuda
durante o desenvolvimento; não há integração com modelos de IA no jogo.
Ao abrir o projeto, a página inicial apresenta o catálogo: um protótipo jogável
e uma lista de jogos futuros.

## Requisitos

- Node.js 20 ou superior
- npm

## Começar

```bash
npm install
npm run dev
```

Abra o endereço exibido pelo Vite e selecione **Jogar agora** no catálogo.
Cada jogo também abre direto pela rota `#/jogos/<id>` (por exemplo,
`#/jogos/rastro-estelar`), que pode ser compartilhada ou recarregada.

## Jogos

- **Rastro Estelar** (nave vista por trás, 7 fases com chefes): WASD ou setas
  para pilotar, **Espaço** para atirar, três vidas; Enter/Espaço reinicia no
  game over. Detalhes de gameplay e decisões: `.github/project-memory.md`.
- **Bosque das Lanternas** (coleta cronometrada) e **Salto das Nuvens**
  (plataforma, 5 fases): protótipos menores.
- O botão **Catálogo** volta à página inicial.

## Comandos

```bash
npm run dev        # servidor de desenvolvimento
npm run typecheck  # verifica os tipos TypeScript
npm run build      # verifica os tipos e gera dist/
npm run preview    # visualiza a build localmente
```

## Estrutura

```text
src/
  main.ts            catálogo e rotas
  style.css
  game/
    config.ts
    rastro-estelar/  RastroEstelarScene.ts, game.json, levels/level-N.json,
                     levelConfig.ts, components/
    platform/        Salto das Nuvens (mesma ideia: game.json + levels/)
    bosque-das-lanternas/
public/              imagens e áudio
```

Em cada jogo, `game.json` guarda os parâmetros globais, `levels/level-N.json`
guarda cenário, ondas e chefe, e `levelConfig.ts` valida esses dados.

Cada jogo é importado somente quando sua rota é aberta. Isso mantém o catálogo
e os outros jogos isolados de falhas de compilação e atualizações HMR de uma
cena inativa; erros ao carregar ou atualizar o jogo ativo aparecem na própria
rota, com opção para tentar novamente.

## Assistente de IA

As personalizações compartilhadas do projeto ficam em `.github/`:

- `copilot-instructions.md`: regras permanentes para o assistente.
- `project-memory.md`: decisões e arquitetura resumidas, carregadas no início
  das sessões pelo hook em `.github/hooks/`.
- `skills/phaser-game-development/SKILL.md`: fluxo especializado para tarefas
  de gameplay com Phaser.

## Documentos

- `docs/plano-monetizacao.md`: **cancelado em 18/12/2026** (sem monetização); só histórico.

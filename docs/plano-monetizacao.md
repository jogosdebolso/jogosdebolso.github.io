# Plano de monetização: Jogos de Bolso (Rastro Estelar e catálogo)

> **Cancelado em 18/12/2026:** o João decidiu não monetizar os jogos (sem SDK de anúncios, Pix de doação nem itch.io pago). Arquivo mantido só como histórico.

> Preparado pelo Claude em 14/11/2026 (tarefa `gamedev-monetizacao`, projeto game-dev). **Proposta para o João decidir; nada foi implementado nem publicado.** Números de mercado vêm de guias de terceiros e mudam: conferir nos termos oficiais antes de decidir.

## 1. Onde estamos (fatos do repositório)
- Catálogo de jogos 2D em **Phaser 3 + TypeScript + Vite**, sem back-end. Jogos: **Rastro Estelar** (nave, 7 fases, chefes, upgrades; o mais completo), **Bosque das Lanternas** e **Salto das Nuvens** (scaffold de plataforma). Gráficos **procedurais** (sem assets de terceiros, o que evita risco de licença).
- Rastro Estelar tem controle por **dedo na tela** (mobile) e por teclado. O repositório hoje é estático (GitHub Pages, `jogosdebolso.github.io`).
- Regra do projeto (`AGENTS.md`): **não introduzir credenciais, serviços externos ou chamadas externas no runtime sem pedido explícito.** Anúncios e SDKs de portais entram nessa regra, então exigem a sua decisão.

## 2. Opções (resumo comparativo)
| Opção | Como funciona | Custo/esforço | Receita esperada | Observação |
|---|---|---|---|---|
| **A. Doação / "pague quanto quiser"** | Link no catálogo (Pix, Apoia-se, Ko-fi) e página no itch.io com preço mínimo 0 | Muito baixo | Baixa e irregular | Sem SDK. Pix pessoa física: chave só no arquivo privado, marcador `[chave Pix]` no repo. |
| **B. itch.io** | Publicar o build HTML5 como jogo web; o criador define a fatia da plataforma (padrão 10%, de 0 a 100%) | Baixo (empacotar `dist/`) | Baixa; um guia cita que a maioria dos jogos pagos ganha menos de US$ 50 por mês | Vitrine e link próprio; pouco tráfego espontâneo. |
| **C. Portais com anúncios (Poki, CrazyGames, GameMonetize)** | O portal hospeda e divide a receita de anúncios (guias citam 45% a 60% ou mais para o dev; Poki 50/50 no tráfego do portal) | Médio: SDK, revisão do portal, regras de conteúdo | Um guia cita US$ 200 a 2.000 por mês para um bom jogo casual; exige jogo polido e retenção | Poki aceita só o anúncio dele no jogo; SDK é obrigatório. |
| **D. AdSense for Games (Ad Placement API)** | Anúncios no seu próprio site, com conta AdSense, aprovação e políticas de jogos HTML5 | Médio/alto | Depende de tráfego **próprio** (hoje quase nenhum) | Exige conta AdSense, domínio com jogos jogáveis e script externo. |
| **E. Compra única / itens** | Pagamento próprio (Stripe etc.) | Alto (pagamento, impostos, suporte) | Incerta | Prematuro para o estágio atual. |

Fontes de apoio: [guia de monetização web (Cinevva)](https://app.cinevva.com/pt-BR/guides/web-game-monetization), [open revenue sharing do itch.io](https://itch.io/updates/introducing-open-revenue-sharing), [AdSense for Games (ajuda)](https://support.google.com/adsense/answer/6328011), [passo a passo de adesão](https://support.google.com/adsense/answer/6277270).

## 3. Recomendação por fases (começar sem custo e medir)
1. **Fase 0, agora (sem decisão externa):** definir o objetivo (renda ou portfólio?) e a métrica mínima: visitas e partidas iniciadas. Sem analytics hoje; escolher uma ferramenta simples só com a sua aprovação (regra do projeto).
2. **Fase 1, baixo custo:** publicar **Rastro Estelar no itch.io** (gratuito, "pague quanto quiser") e pôr no catálogo um link de apoio (Pix com marcador). Mede interesse real sem SDK.
3. **Fase 2, se houver sinal:** testar **um portal** (CrazyGames ou Poki) só com o Rastro Estelar. Requer SDK e polimento (menu, pausa, som, tela cheia, mobile).
4. **Fase 3, só com tráfego próprio:** avaliar **AdSense for Games** no site. Não vale antes de haver audiência.

**Por que nessa ordem:** os guias citados dizem que o ganho depende de tráfego e retenção, e hoje o catálogo não tem audiência medida; antes de integrar SDK é melhor provar que alguém joga.

## 4. Decisões do João
1. **Objetivo:** renda (quanto e em quanto tempo) ou portfólio/diversão?
2. **SDK ou script externo no jogo** (portais ou anúncios) é aceitável? Hoje o `AGENTS.md` proíbe sem pedido explícito.
3. **Doação por Pix** como pessoa física no catálogo: sim ou não? (marcador no repo; valor no arquivo privado)
4. **Criar conta no itch.io:** o Claude não cria contas; a criação e o primeiro envio são seus. O Claude prepara o pacote.
5. **Público:** o jogo é geral ou voltado a crianças? Anúncios e portais têm regras mais rígidas para público infantil.

## 5. Riscos e cuidados
- Anúncios e portais têm **políticas próprias** e podem reprovar o jogo ou o domínio.
- **Menores:** sem coleta de dados no jogo (hoje não há). Qualquer analytics ou anúncio muda isso.
- **Tempo:** a Gift e a O1 ocupam a sprint; esta frente não deve competir com elas antes de 23/11.
- **Expectativa:** os números de receita acima são de guias de terceiros, não de pesquisa independente; tratar como ordem de grandeza.

## 6. O que o Claude pode preparar (sem publicar)
- Empacotar o `dist/` do Rastro Estelar para o itch.io (zip e checklist de página).
- Texto da página (descrição, controles, capturas) e do link de apoio no catálogo.
- Checklist de prontidão para portal: pausa, som mudo, tela cheia, mobile, tempo de carregamento.

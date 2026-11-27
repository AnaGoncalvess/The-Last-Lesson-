# The Last Lesson

Jogo de plataforma e ação 2D em **Unity**, com ambientação escolar sombria. Atravesse três fases, enfrente inimigos e chefes, colete cristais e lâmpadas e encontre a chave que abre a porta de cada fase.

![Unity](https://img.shields.io/badge/Unity-6000.3.7f1-black?logo=unity)
![Render Pipeline](https://img.shields.io/badge/URP-17.3.0-blue)
![Resolução](https://img.shields.io/badge/resolu%C3%A7%C3%A3o-1280x720%20(16%3A9)-green)

---

## Sumário

- [Como jogar](#como-jogar)
- [Controles](#controles)
- [Mecânicas](#mecânicas)
- [Inimigos e chefes](#inimigos-e-chefes)
- [Fases](#fases)
- [Tecnologias](#tecnologias)
- [Como rodar o projeto](#como-rodar-o-projeto)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Resolução e responsividade](#resolução-e-responsividade)
- [Boas práticas para quem contribui](#boas-práticas-para-quem-contribui)
- [Roadmap](#roadmap)
- [Créditos](#créditos)

---

## Como jogar

1. Na **tela inicial**, toque ou clique em **Jogar**.
2. Em cada fase, derrote os inimigos, colete **cristais** e **lâmpadas** e pegue a **chave**.
3. Com a chave em mãos, entre na **porta** para avançar.
4. Na última fase, derrote o chefe final para ver o encerramento do jogo.

Se a vida acabar, aparece a tela de **Game Over** com o resultado da partida (cristais e lâmpadas coletados) e a opção de reiniciar a fase ou voltar ao menu.

## Controles

| Ação | Teclado / Mouse | Gamepad |
|---|---|---|
| Mover | `A` / `D` ou setas `←` `→` | Analógico esquerdo |
| Pular (duplo pulo) | `Espaço` ou `W` | Botão 3 |
| Atacar | `Ctrl` esquerdo ou clique esquerdo | Botão 0 |
| Dash | `Shift` esquerdo | Botão 2 |
| Pausar / Continuar | `Esc` | Botão 1 |

**Celular:** a versão mobile usa botões na tela (esquerda, direita e pulo). O suporte a ataque, dash e pausa por toque está no [Roadmap](#roadmap).

## Mecânicas

**Jogador** (valores padrão, ajustáveis no Inspector do `Player`):

| Mecânica | Detalhe |
|---|---|
| Movimento | Velocidade 9 |
| Pulo | Duplo pulo, com *jump buffer* de 0,15 s |
| Dash | Velocidade 24, duração de 0,16 s, recarga de 0,35 s |
| Ataque corpo a corpo | Alcance 1,5, dano 1, recarga de 0,5 s |
| Vida | Suporta 4 golpes (as marcas de **X** aparecem na prancheta do HUD) |
| Invencibilidade | 1 s após levar dano |

**Fases**
- **Chave e porta:** a saída só abre se o jogador estiver com a chave. Algumas fases também exigem derrotar um inimigo obrigatório.
- **Coletáveis:** cristais (drop de inimigos e chefes) e lâmpadas, contados no HUD e exibidos nos resultados.
- **Perigos:** poços de morte (`DeathPit`) e plataformas móveis.
- **Câmera:** segue o jogador com limites por trecho da fase (Cinemachine e gatilhos de mudança de limite).

## Inimigos e chefes

| Nome | Onde | Comportamento |
|---|---|---|
| **Caderno** | Nivel1 | Persegue o jogador quando ele entra no campo de visão e arremessa bolinhas de papel. Tem 3 pontos de vida e solta cristal ao morrer. |
| **Paulo** (chefe) | Nivel2 | Fase 1: investida em corrida. Fase 2 (ao chegar na metade da vida): ataque de laser. Solta cristal ao morrer. |
| **Bethoront** (chefe final) | Nivel3 | Ataques de cuspida (projétil) e rabada, com barra de vida na tela e vida bem alta. Ao ser derrotado, toca o vídeo de encerramento. |

## Fases

| Cena | Descrição |
|---|---|
| `TelaInicial` | Menu principal |
| `Nivel1` | Primeira fase, com inimigos Caderno |
| `Nivel2` | Chefe Paulo e câmera com limites por trecho |
| `Nivel3` | Chefe final Bethoront e vídeo de encerramento |

Ordem no Build Settings: `TelaInicial` → `Nivel1` → `Nivel2` → `Nivel3`.

## Tecnologias

- **Unity 6000.3.7f1** (Unity 6)
- **Universal Render Pipeline (URP) 17.3.0** com renderer 2D
- **Cinemachine 2.10.7** (câmera)
- **Unity UI (uGUI 2.0)** e **TextMeshPro**
- **Input System 1.18.0** (UI) com o Input Manager clássico (jogabilidade)
- **Video Player** (vídeo de encerramento)
- Pacotes 2D: Animation, Sprite, SpriteShape, Tilemap, PSD Importer, Aseprite

## Como rodar o projeto

**Requisitos**
- [Unity Hub](https://unity.com/download) com o Editor **6000.3.7f1** instalado (inclua o módulo de build da plataforma desejada, por exemplo Android).

**Passos**

```bash
git clone https://github.com/<seu-usuario>/The-Last-Leason.git
```

1. No Unity Hub, clique em **Add > Add project from disk** e selecione a pasta do projeto.
2. Abra com a versão **6000.3.7f1**. Na primeira abertura a Unity importa os assets e isso pode levar alguns minutos.
3. Abra a cena `Assets/Scenes/TelaInicial.unity` e clique em **Play**.

**Gerar um build**
1. **File > Build Profiles** e confirme as 4 cenas, na ordem da seção [Fases](#fases).
2. Escolha a plataforma (Windows, Android, iOS ou WebGL) e clique em **Build**.
3. Para celular, a orientação já está restrita a **paisagem (landscape)**.

## Estrutura do projeto

```
Assets/
├── Animations/        Animações e Animator Controllers
├── Arte/              Sprites de personagem, inimigos, objetos e interface
├── Cenario/           Fundos, cenário e sprite sheets
├── Materials/         Materiais
├── Prefabs/           Câmera base, chave, cristal, lâmpada, projéteis
├── Scenes/            TelaInicial, Nivel1, Nivel2, Nivel3
├── Scripts/
│   ├── Enemies/       Caderno, Paulo e Bethoront (e seus projéteis)
│   ├── Funções/       Coletáveis, Configurações, GameOver, Health, Porta e Chave
│   ├── Player/        Player e animações do jogador
│   └── Systems/       Áudio, pausa, pontuação, fade, plataformas, pool de objetos
├── Sons/              Música e efeitos sonoros
└── _Recovery/         Backups automáticos da Unity (pode ser ignorada)
```

## Resolução e responsividade

O jogo é desenhado em **1280x720 (16:9)** e se adapta a qualquer tela:

- **Câmera:** o script `CameraAspectFitter` roda sozinho em todas as cenas e mantém a área do jogo em 16:9, com barras pretas nas sobras (laterais ou em cima e embaixo).
- **Interface:** todos os Canvas usam *Scale With Screen Size*, referência **1280x720** e modo **Expand**. A UI usa a mesma escala da área do jogo e nunca é cortada.
- **Janela:** redimensionável no PC. No celular, apenas paisagem.

## Boas práticas para quem contribui

- **Novos Canvas:** use referência 1280x720 e modo Expand. Ancore os elementos ao centro, não use *stretch* em HUDs.
- **Tamanho de botões no celular:** mantenha alvos de toque com pelo menos **80 a 100 unidades** do Canvas (cerca de 7 a 9 mm em um celular de 6,5").
- **Texturas e sprite sheets:** mantenha a maior dimensão em **4096 px ou menos** e use compressão (ASTC no Android e iOS). Sheets maiores falham em parte dos aparelhos Android e aparecem como retângulo branco.
- **Rigidbody2D do jogador e de objetos móveis:** deixe *Interpolate* ligado, para evitar tremida em telas de 90 e 120 Hz.
- **Nomes de cena:** use exatamente `TelaInicial`, `Nivel1`, `Nivel2` e `Nivel3`, respeitando maiúsculas e minúsculas.
- **`Assets/_Recovery/`:** é gerada pela Unity e não deve ser versionada.

## Roadmap

- [ ] Controles touch completos: ataque, dash e botão de pausa
- [ ] Botões de interface maiores no celular
- [ ] Interpolação do `Rigidbody2D` do jogador
- [ ] `AspectRatioFitter` no vídeo de encerramento
- [ ] Revisar limites de câmera (`LimiteCameraX` e Confiner do Cinemachine)

## Créditos

<!-- Preencha: autores/equipe, arte, música e efeitos sonoros, bibliotecas de terceiros. -->

## Licença

<!-- Preencha: tipo de licença do projeto. -->

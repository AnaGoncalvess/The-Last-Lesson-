<div align="center">

<img src="docs/banner.png" alt="The Last Lesson" width="100%">

<br>

![Unity](https://img.shields.io/badge/Unity-6000.3.7f1-000000?style=for-the-badge&logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/URP-17.3.0-1f6feb?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Resolução](https://img.shields.io/badge/1280x720-16%3A9-8b1a1f?style=for-the-badge)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-e8a317?style=for-the-badge)

<h3>Atravesse a escola. Enfrente os chefes. Sobreviva à última lição.</h3>

<p>
  <a href="#%EF%B8%8F-como-jogar">Como jogar</a> &nbsp;•&nbsp;
  <a href="#%EF%B8%8F-controles">Controles</a> &nbsp;•&nbsp;
  <a href="#-inimigos-e-chefes">Chefes</a> &nbsp;•&nbsp;
  <a href="#%EF%B8%8F-fases">Fases</a> &nbsp;•&nbsp;
  <a href="#-como-rodar-o-projeto">Instalação</a> &nbsp;•&nbsp;
  <a href="#%EF%B8%8F-roadmap">Roadmap</a>
</p>

<img src="docs/gameover.gif" alt="Tela de Game Over animada" width="640">

<sub>A tela de Game Over, com a arte do próprio jogo.</sub>

</div>

<br>

## 🎮 Sobre

**The Last Lesson** é um jogo de **plataforma e ação 2D** feito em Unity, com ambientação escolar sombria. Você atravessa três fases, derrota inimigos e chefes, coleta cristais e lâmpadas e encontra a chave que abre a porta de cada fase.

<table>
  <tr>
    <td align="center" width="25%"><h3>🏃</h3><b>Duplo pulo<br>e dash</b></td>
    <td align="center" width="25%"><h3>⚔️</h3><b>Combate<br>corpo a corpo</b></td>
    <td align="center" width="25%"><h3>👹</h3><b>2 chefes<br>com fases</b></td>
    <td align="center" width="25%"><h3>📱</h3><b>PC e<br>celular</b></td>
  </tr>
</table>

---

## 🕹️ Como jogar

1. Na **tela inicial**, toque ou clique em **Jogar**.
2. Em cada fase, derrote os inimigos, colete **cristais** e **lâmpadas** e pegue a **chave** 🔑.
3. Com a chave em mãos, entre na **porta** 🚪 para avançar.
4. Na última fase, derrote o chefe final para ver o encerramento do jogo.

> [!NOTE]
> Se a vida acabar, aparece o **Game Over** com o resultado da partida (cristais e lâmpadas coletados) e a opção de reiniciar a fase ou voltar ao menu.

---

## ⌨️ Controles

| Ação | Teclado / Mouse | Gamepad |
|:--|:--|:--|
| **Mover** | <kbd>A</kbd> <kbd>D</kbd> ou <kbd>←</kbd> <kbd>→</kbd> | Analógico esquerdo |
| **Pular** (duplo pulo) | <kbd>Espaço</kbd> ou <kbd>W</kbd> | Botão 3 |
| **Atacar** | <kbd>Ctrl</kbd> ou clique esquerdo | Botão 0 |
| **Dash** | <kbd>Shift</kbd> | Botão 2 |
| **Pausar / Continuar** | <kbd>Esc</kbd> | Botão 1 |

> [!NOTE]
> **Celular:** a versão mobile usa botões na tela (esquerda, direita e pulo). Ataque, dash e pausa por toque estão no [Roadmap](#%EF%B8%8F-roadmap).

---

## ⚔️ Mecânicas

<details open>
<summary><b>🧍 Jogador</b> (valores padrão, ajustáveis no Inspector do <code>Player</code>)</summary>

<br>

| Mecânica | Detalhe |
|:--|:--|
| 🏃 **Movimento** | Velocidade 9 |
| ⬆️ **Pulo** | Duplo pulo, com *jump buffer* de 0,15 s |
| 💨 **Dash** | Velocidade 24, duração de 0,16 s, recarga de 0,35 s |
| 🗡️ **Ataque** | Alcance 1,5, dano 1, recarga de 0,5 s |
| ❤️ **Vida** | Suporta 4 golpes (as marcas de **X** aparecem na prancheta do HUD) |
| 🛡️ **Invencibilidade** | 1 s após levar dano |

</details>

<details open>
<summary><b>🗺️ Fases</b></summary>

<br>

- 🔑 **Chave e porta:** a saída só abre com a chave. Algumas fases também exigem derrotar um inimigo obrigatório.
- 💎 **Coletáveis:** cristais (drop de inimigos e chefes) e lâmpadas, contados no HUD e exibidos nos resultados.
- ☠️ **Perigos:** poços de morte (`DeathPit`) e plataformas móveis.
- 🎥 **Câmera:** segue o jogador com limites por trecho da fase (Cinemachine e gatilhos de mudança de limite).

</details>

---

## 👹 Inimigos e chefes

| | Nome | Onde | Comportamento |
|:-:|:--|:-:|:--|
| 📓 | **Caderno** | Nivel1 | Persegue o jogador quando ele entra no campo de visão e arremessa bolinhas de papel. 3 pontos de vida. Solta cristal ao morrer. |
| 💥 | **Paulo** <sub>chefe</sub> | Nivel2 | **Fase 1:** investida em corrida.<br>**Fase 2** (na metade da vida): ataque de laser. Solta cristal ao morrer. |
| 👹 | **Bethoront** <sub>chefe final</sub> | Nivel3 | Ataques de cuspida (projétil) e rabada, com barra de vida na tela e vida bem alta. Ao ser derrotado, toca o vídeo de encerramento. |

---

## 🗺️ Fases

```mermaid
flowchart LR
    A(["🏠 Tela Inicial"]) --> B["📓 Nível 1<br/>Cadernos"]
    B -->|"🔑 chave + porta"| C["💥 Nível 2<br/>Chefe Paulo"]
    C -->|"🔑 chave + porta"| D["👹 Nível 3<br/>Chefe Bethoront"]
    D -->|"vitória"| E(["🎬 Encerramento"])
    E --> A
    B -.->|"vida zerada"| G["💀 Game Over"]
    C -.->|"vida zerada"| G
    D -.->|"vida zerada"| G
    G -.-> A
```

| Cena | Descrição |
|:--|:--|
| `TelaInicial` | Menu principal |
| `Nivel1` | Primeira fase, com inimigos Caderno |
| `Nivel2` | Chefe Paulo e câmera com limites por trecho |
| `Nivel3` | Chefe final Bethoront e vídeo de encerramento |

---

## 🧰 Tecnologias

<div align="center">

![Unity](https://img.shields.io/badge/Unity%206-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![URP 2D](https://img.shields.io/badge/URP%202D-17.3.0-1f6feb?style=flat-square)
![Cinemachine](https://img.shields.io/badge/Cinemachine-2.10.7-6e40c9?style=flat-square)
![uGUI](https://img.shields.io/badge/uGUI-2.0-444?style=flat-square)
![TextMeshPro](https://img.shields.io/badge/TextMeshPro-444?style=flat-square)
![Input System](https://img.shields.io/badge/Input%20System-1.18.0-0a7e8c?style=flat-square)
![Video Player](https://img.shields.io/badge/Video%20Player-444?style=flat-square)

</div>

Também usa os pacotes 2D da Unity: Animation, Sprite, SpriteShape, Tilemap, PSD Importer e Aseprite. A jogabilidade lê o Input Manager clássico, e a interface usa o Input System.

---

## 🚀 Como rodar o projeto

**Requisitos:** [Unity Hub](https://unity.com/download) com o Editor **6000.3.7f1** (inclua o módulo da plataforma desejada, por exemplo Android).

```bash
git clone https://github.com/<seu-usuario>/The-Last-Leason.git
```

1. No Unity Hub, clique em **Add > Add project from disk** e selecione a pasta do projeto.
2. Abra com a versão **6000.3.7f1**. Na primeira abertura a Unity importa os assets e isso pode levar alguns minutos.
3. Abra `Assets/Scenes/TelaInicial.unity` e clique em **Play** ▶️.

<details>
<summary><b>📦 Gerar um build</b></summary>

<br>

1. **File > Build Profiles** e confirme as 4 cenas, na ordem: `TelaInicial` → `Nivel1` → `Nivel2` → `Nivel3`.
2. Escolha a plataforma (Windows, Android, iOS ou WebGL) e clique em **Build**.
3. Para celular, a orientação já está restrita a **paisagem (landscape)**.

</details>

<details>
<summary><b>📁 Estrutura do projeto</b></summary>

<br>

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

</details>

---

## 📱 Resolução e responsividade

O jogo é desenhado em **1280x720 (16:9)** e se adapta a qualquer tela:

| | |
|:--|:--|
| 🎥 **Câmera** | O script `CameraAspectFitter` roda sozinho em todas as cenas e mantém a área do jogo em 16:9, com barras pretas nas sobras (laterais ou em cima e embaixo). |
| 🖼️ **Interface** | Todos os Canvas usam *Scale With Screen Size*, referência **1280x720** e modo **Expand**. A UI usa a mesma escala da área do jogo e nunca é cortada. |
| 🪟 **Janela** | Redimensionável no PC. No celular, apenas paisagem. |

<details>
<summary><b>🤝 Boas práticas para quem contribui</b></summary>

<br>

- **Novos Canvas:** use referência 1280x720 e modo Expand. Ancore os elementos ao centro e evite *stretch* em HUDs.
- **Botões no celular:** mantenha alvos de toque com pelo menos **80 a 100 unidades** do Canvas (cerca de 7 a 9 mm em um celular de 6,5").
- **Texturas e sprite sheets:** mantenha a maior dimensão em **4096 px ou menos** e use compressão (ASTC no Android e iOS). Sheets maiores falham em parte dos aparelhos Android e aparecem como retângulo branco.
- **Rigidbody2D do jogador e de objetos móveis:** deixe *Interpolate* ligado, para evitar tremida em telas de 90 e 120 Hz.
- **Nomes de cena:** use exatamente `TelaInicial`, `Nivel1`, `Nivel2` e `Nivel3`, respeitando maiúsculas e minúsculas.
- **`Assets/_Recovery/`:** é gerada pela Unity e não deve ser versionada.

</details>

---

## 🛣️ Roadmap

- [ ] Controles touch completos: ataque, dash e botão de pausa
- [ ] Botões de interface maiores no celular
- [ ] Interpolação do `Rigidbody2D` do jogador
- [ ] `AspectRatioFitter` no vídeo de encerramento
- [ ] Revisar limites de câmera (`LimiteCameraX` e Confiner do Cinemachine)

---

## 💬 Créditos

<!-- Preencha: autores/equipe, arte, música e efeitos sonoros, bibliotecas de terceiros. -->

## 📄 Licença

<!-- Preencha: tipo de licença do projeto. -->

<br>

<div align="center">
  <sub>Feito com Unity 🎮 e muito giz na lousa.</sub>
</div>

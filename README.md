# HorrorGame

HorrorGame é um jogo de horror em 2D desenvolvido no Unity. O jogador explora uma vila sombria, atravessa diferentes áreas e recolhe três chaves antes de tentar abrir a porta do bunker.

O projeto foi desenvolvido por **Rui Silva** no âmbito do mestrado em Computer Games Programming.

<iframe width="560" height="315" src="https://www.youtube.com/embed/UCmuo3ThDc0?si=V3JOSI73r0rMMPTy" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Objetivo

Explorar o cenário, evitar os zombies e encontrar as três chaves necessárias para desbloquear a porta do bunker.

## Mecânicas

- Movimento top-down em 2D
- Interação com objetos através de proximidade
- Sistema de saúde com três pontos de vida
- Zombies com deteção, perseguição e ataque
- Recolha de chaves
- Porta do bunker que exige três chaves
- Transições entre áreas e limites de câmara
- Lanterna que acompanha a direção do jogador
- Ambiente sonoro específico para vila, cemitério e bunker
- Efeitos sonoros para portas, chaves e zombies
- Menu de pausa

## Controles

| Ação | Teclado | Comando |
|---|---|---|
| Movimento | `W`, `A`, `S`, `D` ou setas direcionais | Left stick / D-pad |
| Interagir | `E` | — |
| Pausar / retomar | `Esc` | — |

## Como executar

### Requisitos

- Unity **6000.4.7f1** ou uma versão compatível
- Git, opcional, para obter o repositório

### Abrir no Unity

1. Instala o Unity 6000.4.7f1 com o Unity Hub.
2. Seleciona **Open Project** no Unity Hub.
3. Abre a pasta raiz deste repositório.
4. Abre a cena principal do jogo em `Assets/Scenes/Game.unity`.
5. Seleciona **Play** no Editor.

Também está disponível uma cena `Assets/Scenes/MainMenu.unity` e uma cena de exemplo em `Assets/Scenes/SampleScene.unity`.

## Estrutura do projeto

```text
Assets/
├── Audio/          # Ambientes, passos e efeitos sonoros
├── Scenes/         # Cenas do jogo
├── Scripts/        # Scripts C#
├── Sprites/        # Sprites e elementos visuais
├── Tilesets/       # Paletas e prefabs de tiles
└── Settings/       # Configurações de renderização
Packages/           # Dependências do projeto Unity
ProjectSettings/    # Configurações do Unity
```

## Scripts principais

- `PlayerMovement.cs` — movimento, animação e direção atual do jogador
- `PlayerHealth.cs` — pontos de vida, cooldown de dano e morte
- `ZombieAI.cs` — deteção, perseguição, ataque e reinício do zombie
- `KeyPickup.cs` — recolha das chaves
- `BunkerDoor.cs` — validação das três chaves e abertura da porta
- `InteractionDetector.cs` — deteção e execução de interações
- `MapTransition.cs` — transições entre áreas e atualização da câmara
- `AudioManager.cs` — ambientes, efeitos e música de perseguição
- `PauseSystem.cs` — pausa e retoma do jogo
- `FlashlightFollow.cs` — orientação da lanterna

## Tecnologias

- Unity 6000.4.7f1
- C#
- Unity 2D
- Universal Render Pipeline 2D
- New Input System
- Cinemachine
- TextMesh Pro

## Build

Para gerar uma versão do jogo:

1. Abre **File > Build Profiles** no Unity.
2. Seleciona a plataforma pretendida.
3. Confirma que a cena inicial está incluída em **Build Profiles > Scene List**.
4. Seleciona **Build** ou **Build and Run**.

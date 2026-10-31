***
![HierarquiaDeDiretorios](https://github.com/user-attachments/assets/c53aff8d-fa2d-4288-a649-7cfceeacb875)


A organização da estrutura de arquivos e pastas desempenha um papel crucial na eficiência e na facilidade de manutenção. A hierarquia bem organizada não apenas facilita a navegação, mas também otimiza o fluxo de trabalho e a colaboração entre membros da equipe. Segue abaixo a estrutura de diretórios dos nossos projetos.
***

## Estrutura de Diretórios Utilizada
```
ProjectRoot
├── Content
│   ├── Assets
│   │   ├── Animations
│   │   │   ├── Archtectures
│   │   │   │   └── InteractionPlatforms
│   │   │   │       ├── Elevador01
│   │   │   │       └── Plataforma_01
│   │   │   └── Characters
│   │   │       └── Player
│   │   │           ├── CustomPlayer
│   │   │           ├── DefaultAnimations
│   │   │           │   ├── Death
│   │   │           │   ├── Pistol
│   │   │           │   │   ├── Aim
│   │   │           │   │   ├── Jog
│   │   │           │   │   ├── Jump
│   │   │           │   │   └── Walk
│   │   │           │   ├── Rifle
│   │   │           │   │   ├── AIM
│   │   │           │   │   ├── HitReact
│   │   │           │   │   ├── Jog
│   │   │           │   │   ├── Jump
│   │   │           │   │   └── Walk
│   │   │           │   └── Unarmed
│   │   │           │       ├── Attack
│   │   │           │       ├── Jog
│   │   │           │       ├── Jump
│   │   │           │       └── Walk
│   │   │           ├── FreeAnimationLibrary
│   │   │           │   ├── Climbing_Animations
│   │   │           │   │   ├── Climbing
│   │   │           │   │   ├── Idle
│   │   │           │   │   ├── WallChange
│   │   │           │   │   └── WallGrab_unGrab
│   │   │           │   ├── Counter-Finisher
│   │   │           │   ├── Cover
│   │   │           │   ├── Crouch
│   │   │           │   ├── FallLoop
│   │   │           │   ├── Idle
│   │   │           │   ├── Interaction
│   │   │           │   ├── Jog
│   │   │           │   ├── Jump
│   │   │           │   ├── Ladder
│   │   │           │   ├── LandingRoll
│   │   │           │   ├── LedgeClimb
│   │   │           │   ├── Mantle
│   │   │           │   ├── Pole
│   │   │           │   ├── Revive
│   │   │           │   ├── Slide
│   │   │           │   ├── Stair
│   │   │           │   ├── Swim
│   │   │           │   ├── UnarmedProne
│   │   │           │   ├── Vault
│   │   │           │   └── Walk
│   │   │           └── ST_Characters_JC
│   │   │               ├── Female
│   │   │               └── Male
│   │   └── Models
│   │       ├── Archtectures
│   │       │   └── InteractivePlatforms
│   │       │       ├── Checkpoint01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       ├── Elevador01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       ├── Piso_central01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       ├── Plataforma01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       ├── Plataforma_de_ativacao01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       └── Plataforma_de_ativacao02
│   │       │           └── Meshes
│   │       ├── Characters
│   │       │   └── Player
│   │       │       ├── MC_Cruz01
│   │       │       │   ├── Materials
│   │       │       │   ├── Meshes
│   │       │       │   └── Textures
│   │       │       └── ST_Character
│   │       │           ├── Materials
│   │       │           ├── Meshes
│   │       │           │   └── SKs
│   │       │           └── Textures
│   │       ├── Nature
│   │       │   └── Vegetation
│   │       │       ├── Bushes
│   │       │       │   └── Materials
│   │       │       ├── Flowers
│   │       │       │   └── Materials
│   │       │       ├── Grasses
│   │       │       │   └── Materials
│   │       │       ├── Herbs
│   │       │       │   └── Materials
│   │       │       └── Shared
│   │       │           ├── ColorCurves
│   │       │           │   ├── Flowers
│   │       │           │   ├── Grasses
│   │       │           │   ├── Leaves
│   │       │           │   └── Trunks
│   │       │           └── Textures
│   │       └── PrototypeElements
│   │           ├── BlockoutObjects
│   │           │   ├── Materials
│   │           │   └── Meshes
│   │           ├── InteractiveObjects
│   │           │   ├── Materials
│   │           │   └── Meshes
│   │           ├── LightCorrection
│   │           │   ├── Materials
│   │           │   └── Meshes
│   │           ├── Mannequins
│   │           │   ├── Materials
│   │           │   ├── Meshes
│   │           │   └── Rigs
│   │           └── ShaderTestObjects
│   │               ├── Materials
│   │               └── Meshes
│   ├── Blueprints
│   │   └── Gameplay
│   │       └── CharacterPlayer
│   │           └── Inputs
│   ├── Developers
│   ├── GameMode
│   ├── Scenes
│   │   └── MapLevels
│   │       ├── MAP_Level01
│   │       │   └── Blocagem
│   │       └── MAP_Prototype
│   ├── Splash
│   ├── UserInterface
│   └── VFX
│       └── Shaders
│           └── Surfaces
│               ├── Prototype
│               │   ├── MaterialFunctions
│               │   └── Resources
│               ├── Standard
│               │   ├── MaterialFunctions
│               │   │   ├── ParametersFunctions
│               │   │   └── SystemFunctions
│               │   └── Resources
│               │       ├── Enumerations
│               │       ├── MaterialParameterCollection
│               │       └── Textures
│               └── Vegetation
│                   ├── MaterialFunctions
│                   └── Resources
├── [].gitignore
├── [].gitattributes
├── [] LICENSE
└── [] README
```
***
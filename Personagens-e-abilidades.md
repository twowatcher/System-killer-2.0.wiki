# 🎭 Personagens e Abilities

O **System-killer-2.0** foi desenvolvido para permitir que diferentes personagens tenham diferentes funções, estatísticas e habilidades.

Os personagens são divididos em dois grupos principais:

```text
🎭 PERSONAGENS
│
├── 🧑 Survivors
│   ├── Survivor 1
│   ├── Survivor 2
│   └── Survivor 3
│
└── 👹 Killers
    ├── Killer 1
    ├── Killer 2
    └── Killer 3
```

Cada personagem pode possuir suas próprias **Tools, habilidades, velocidade, vida e outras características**.

---

## 🧑 Survivors

Os **Survivors (Sobreviventes)** são os jogadores que precisam sobreviver durante o round.

Dependendo do personagem escolhido, um Survivor pode receber habilidades diferentes.

Exemplo:

```text
🧑 Survivor

⚔️ Espada
🍗 Frango
💨 Dash
```

Outro personagem pode possuir:

```text
🧑 Survivor 2

🩹 Cura
🔦 Lanterna
💨 Dash
```

Isso permite criar diferentes estilos de jogo.

---

## 👹 Killers

O **Killer (Assassino)** é o jogador responsável por eliminar os Survivors.

Assim como os Survivors, cada Killer pode possuir suas próprias habilidades.

Exemplo:

```text
👹 Killer

🔪 Faca
👹 Poder
💨 Dash
```

Outro Killer poderia ter:

```text
👹 Killer 2

🪓 Machado
🌀 Teleporte
👁️ Visão
```

Dessa maneira, cada Killer pode ter uma jogabilidade diferente.

---

# ⚔️ Abilities

As **Abilities** são as habilidades que cada personagem pode utilizar durante a partida.

Elas podem ser implementadas através de `Tools`, `RemoteEvents`, `LocalScripts` e `Scripts`, dependendo da função da habilidade.

Exemplo:

```text
Personagem
    ↓
Abilities
    ├── Ability 1
    ├── Ability 2
    └── Ability 3
```

---

## 🛠️ Sistema de Tools por personagem

Uma das possibilidades do sistema é entregar Tools diferentes dependendo do personagem.

Exemplo:

```text
┌─────────────────┐
│     SURVIVOR    │
├─────────────────┤
│ ⚔️ Espada       │
│ 🍗 Frango       │
│ 💨 Dash         │
└─────────────────┘

┌─────────────────┐
│      KILLER     │
├─────────────────┤
│ 🔪 Faca         │
│ 👹 Poder        │
│ 💨 Dash         │
└─────────────────┘
```

A ideia é que o jogador **não receba todas as Tools do jogo**, mas somente aquelas que pertencem ao personagem que está utilizando.

Isso evita que um Survivor, por exemplo, receba acidentalmente uma habilidade exclusiva de Killer.

---

# 📦 Organização dos personagens

Uma estrutura recomendada para o `ServerStorage` é:

```text
ServerStorage
└── Personagens
    ├── Sobreviventes
    │   ├── Survivor1
    │   ├── Survivor2
    │   └── Survivor3
    │
    └── Assassinos
        ├── Killer1
        ├── Killer2
        └── Killer3
```

Cada personagem deve ser um `Model` válido.

Para funcionar corretamente como personagem do Roblox, o modelo deve possuir os componentes necessários, como:

```text
Model
├── Humanoid
├── HumanoidRootPart
└── Corpo / Parts
```

> ⚠️ Os nomes e componentes utilizados devem corresponder ao sistema de personagens implementado no script.

---

# 📊 Estatísticas dos personagens

No futuro, cada personagem pode possuir estatísticas próprias.

Exemplo:

```text
🧑 Survivor

❤️ Vida: 100
🏃 Velocidade: 16
⚡ Stamina: 100

Abilities:
- Dash
- Cura
- Lanterna
```

E um Killer:

```text
👹 Killer

❤️ Vida: 150
🏃 Velocidade: 18
⚡ Stamina: 120

Abilities:
- Faca
- Poder
- Dash
```

Isso permite criar personagens fortes em determinadas áreas sem deixar todos iguais.

---

# 🧩 Exemplo de configuração

Uma maneira organizada de configurar personagens é utilizar uma tabela:

```lua
local Characters = {

    Survivors = {

        Survivor1 = {
            Tools = {
                "Espada",
                "Frango",
                "Dash"
            },

            Health = 100,
            WalkSpeed = 16
        },

        Survivor2 = {
            Tools = {
                "Cura",
                "Lanterna",
                "Dash"
            },

            Health = 110,
            WalkSpeed = 15
        }

    },

    Killers = {

        Killer1 = {
            Tools = {
                "Faca",
                "Poder",
                "Dash"
            },

            Health = 150,
            WalkSpeed = 18
        }

    }

}
```

> 💡 Essa é uma estrutura de exemplo. Os nomes e propriedades devem ser adaptados ao sistema utilizado no jogo.

---

# 🎯 Seleção do personagem

O sistema pode funcionar em diferentes modelos de seleção.

### Seleção automática

O sistema escolhe automaticamente o personagem:

```text
Jogador
   ↓
Killer/Survivor definido
   ↓
Personagem escolhido
   ↓
Tools entregues
```

### Seleção pelo jogador

O jogador escolhe seu personagem antes da partida:

```text
🧑 ESCOLHA SEU PERSONAGEM

[ Survivor 1 ]

[ Survivor 2 ]

[ Survivor 3 ]
```

Depois da seleção:

```text
Personagem escolhido
        ↓
Round começa
        ↓
Sistema aplica personagem
```

---

# 🔄 Troca de personagem

Caso o sistema permita troca de personagem, é importante remover corretamente os elementos do personagem anterior antes de aplicar o novo.

Fluxo recomendado:

```text
Personagem atual
      ↓
Remover Tools antigas
      ↓
Remover personagem antigo
      ↓
Selecionar novo personagem
      ↓
Aplicar novo personagem
      ↓
Entregar novas Tools
```

Isso evita problemas como:

```text
❌ Survivor possui Tool de Killer
❌ Tools duplicadas
❌ Habilidades antigas continuam funcionando
❌ Personagem errado aparece no round
```

---

# 🛡️ Separação entre Killer e Survivor

É importante manter uma separação clara entre os dois tipos.

```text
                    PERSONAGEM
                        │
              ┌─────────┴─────────┐
              ↓                   ↓
          SURVIVOR              KILLER
              │                   │
              ↓                   ↓
       Tools de Survivor    Tools de Killer
              │                   │
              ↓                   ↓
         Abilities            Abilities
```

Isso facilita a manutenção do projeto e reduz a possibilidade de entregar habilidades incorretas.

---

# 🚀 Futuras possibilidades

O sistema de personagens pode ser expandido para incluir:

```text
🎭 Personagens
├── ❤️ Vida
├── 🏃 Velocidade
├── ⚡ Stamina
├── 🛡️ Defesa
├── ⚔️ Dano
├── 💨 Habilidades
├── ⏱️ Cooldowns
├── 🎨 Skins
├── 💰 Preço
├── ⭐ Raridade
└── 📈 Nível
```

Também é possível adicionar personagens exclusivos, por exemplo:

```text
👹 Killers
├── Killer Classic
├── Killer Shadow
├── Killer Phantom
└── Killer X

🧑 Survivors
├── Survivor Classic
├── Survivor Medic
├── Survivor Scout
└── Survivor Runner
```

---

# 💡 Boas práticas

### ✅ Mantenha os personagens organizados

Utilize pastas separadas para Killers e Survivors.

### ✅ Evite Tools duplicadas

Antes de entregar novas Tools, remova as antigas quando necessário.

### ✅ Use nomes consistentes

Por exemplo:

```text
Killer1
Killer2
Killer3
```

ou:

```text
Shadow
Phantom
Reaper
```

Evite misturar diferentes padrões sem necessidade.

### ✅ Centralize as configurações

Se possível, mantenha as informações dos personagens em uma tabela ou módulo de configuração.

Isso facilita adicionar novos personagens sem modificar várias partes do sistema.

---

# 📌 Resumo

O sistema de personagens permite transformar o Killer System em uma experiência muito mais completa.

A estrutura principal é:

```text
🎭 Personagem
      ↓
🧑 Survivor ou 👹 Killer
      ↓
📊 Estatísticas
      ↓
⚔️ Abilities
      ↓
🛠️ Tools
      ↓
🎮 Jogabilidade
```

Com essa estrutura, novos personagens podem ser adicionados ao projeto sem precisar reconstruir todo o sistema.
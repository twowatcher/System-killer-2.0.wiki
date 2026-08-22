```

          ⠀⠀⠀⣀⣀⣀⣀⣀⠀⠀⠀
        ⠀⣠⣶⣿⣿⣿⣿⣿⣿⣶⣄⠀
       ⢰⣿⣿⣿⡿⠿⠿⢿⣿⣿⣿⡆
       ⣿⣿⣿⠃⠀⠀⠀⠀⢹⣿⣿⣿
       ⢿⣿⣿⣦⣄⠀⠀⣠⣴⣿⣿⡿
        ⠙⢿⣿⣿⣿⣿⣿⣿⡿⠋
           ⠈⠛⠿⠿⠛⠁

        S Y S T E M   K I L L E R
```
# 🎮 Como funciona o Killer System

O **System-killer-2.0** é um sistema de partidas assimétricas desenvolvido em **Luau para Roblox**. A ideia principal é colocar um jogador no papel de **Killer (Assassino)** enquanto os demais jogadores atuam como **Survivors (Sobreviventes)**.

O sistema controla automaticamente o ciclo da partida, desde a espera dos jogadores até o final do round.

---

## 🔄 Ciclo da partida

O funcionamento básico segue esta sequência:

```text
👥 Jogadores entram
        ↓
🏠 Lobby
        ↓
⏱️ Intermission
        ↓
🎲 Escolha do Killer
        ↓
⚔️ Preparação dos jogadores
        ↓
📍 Teleporte para os Spawns
        ↓
🎮 Round começa
        ↓
👹 Killer vs Survivors
        ↓
🏁 Condição de vitória
        ↓
📊 Resultado da partida
        ↓
🔄 Respawn
        ↓
🏠 Novo Lobby
```

Cada etapa possui uma função específica dentro do sistema.

---

## 👥 1. Entrada dos jogadores

Quando os jogadores entram no servidor, eles ficam no **Lobby** aguardando uma quantidade mínima de jogadores.

Essa quantidade pode ser configurada através de:

```lua
local MIN_PLAYERS = 2
```

Por exemplo, com:

```lua
MIN_PLAYERS = 2
```

o sistema precisa de pelo menos **2 jogadores** para iniciar uma partida.

Se a quantidade mínima não for atingida, o sistema continua aguardando.

---

## ⏱️ 2. Intermission

Quando o número mínimo de jogadores é atingido, começa a contagem da **Intermission**.

Exemplo:

```lua
local INTERMISSION = 30
```

Nesse caso, os jogadores têm **30 segundos** antes do início da partida.

Durante esse período, o sistema pode atualizar o timer mostrado na interface.

```text
INTERMISSION

Partida começando em:
        30
        29
        28
        ...
        03
        02
        01
```

---

## 🎲 3. Escolha do Killer

Depois da Intermission, o sistema escolhe quem será o Killer.

O sistema pode utilizar um sistema de **chance**, permitindo que jogadores que ainda não foram escolhidos tenham uma probabilidade maior de serem selecionados.

Exemplo:

```text
Player A → 10%
Player B → 20%
Player C → 50%
Player D → 20%
```

O jogador selecionado passa a ser o **Killer** daquela rodada.

O sistema também possui configurações relacionadas à chance:

```lua
local USE_KILLER_CHANCE = true
local KILLER_CHANCE_INCREMENT = 10
local KILLER_MAX_CHANCE = 100
```

### `USE_KILLER_CHANCE`

Define se o sistema de chance será utilizado.

```lua
true
```

Ativa o sistema.

```lua
false
```

Desativa o sistema.

### `KILLER_CHANCE_INCREMENT`

Define quanto a chance de um jogador aumenta quando ele não é escolhido.

### `KILLER_MAX_CHANCE`

Define o limite máximo da chance.

---

## 🎭 4. Definição dos personagens

Depois que o Killer é escolhido, os jogadores são separados em dois grupos:

```text
👹 KILLER
     ↓
Um jogador

🧑 SURVIVORS
     ↓
Todos os outros jogadores
```

Cada grupo pode utilizar personagens diferentes.

### Killer

O Killer recebe seu personagem correspondente e suas respectivas habilidades.

### Survivors

Os demais jogadores recebem seus personagens de Survivor.

Essa estrutura permite criar diferentes personagens e habilidades para cada lado.

---

## 🛠️ 5. Tools e habilidades

Depois da definição dos personagens, o sistema pode entregar as **Tools** correspondentes.

Por exemplo:

```text
SURVIVOR
├── ⚔️ Espada
├── 🍗 Frango
└── 💨 Dash

KILLER
├── 🔪 Faca
├── 👹 Poder
└── 💨 Dash
```

As Tools podem ser armazenadas no `ServerStorage` e entregues ao jogador durante a preparação da rodada.

Isso permite que cada personagem tenha seu próprio conjunto de habilidades.

---

## 📍 6. Teleporte para os Spawns

Quando todos os jogadores estão preparados, eles são enviados para os locais correspondentes.

Estrutura esperada:

```text
Workspace
└── Spawns
    ├── Survivors
    ├── Killer
    └── Lobby
```

Os Survivors são enviados para:

```text
Workspace.Spawns.Survivors
```

O Killer é enviado para:

```text
Workspace.Spawns.Killer
```

E o Lobby pode ser utilizado antes ou depois da partida:

```text
Workspace.Spawns.Lobby
```

Cada pasta deve possuir pelo menos uma `Part` válida para o sistema utilizar como ponto de teleporte.

---

## ⏳ 7. Countdown inicial

Antes do round começar, existe uma pequena contagem regressiva.

Exemplo:

```lua
local START_COUNTDOWN = 5
```

Na tela:

```text
ROUND STARTING

5
4
3
2
1

GO!
```

Depois que essa contagem termina, a partida começa oficialmente.

---

## ⚔️ 8. O Round

Durante o round, o Killer deve enfrentar os Survivors.

O tempo da partida pode ser configurado através de:

```lua
local ROUND_TIME = 120
```

Nesse exemplo, o round possui **120 segundos**.

O timer pode ser mostrado na interface:

```text
        01:59
```

e continuar diminuindo até:

```text
        00:00
```

---

## 🏆 9. Condições de vitória

A partida pode terminar de diferentes maneiras.

### 👹 Killer vence

O Killer vence quando consegue eliminar todos os Survivors.

```text
👹 Killer
   ↓
⚔️
   ↓
❌ Survivor
❌ Survivor
❌ Survivor

🏆 KILLER VENCEU
```

### 🧑 Survivors vencem

Os Survivors podem vencer caso consigam sobreviver até o final do tempo ou quando a condição de vitória configurada pelo sistema for alcançada.

```text
⏱️ Tempo acabou

👹 Killer ❌

🧑 Survivor ✅
🧑 Survivor ✅
🧑 Survivor ✅

🏆 SURVIVORS VENCERAM
```

---

## 📊 10. Resultado da partida

Quando o round termina, o sistema entra em uma pequena etapa de resultado.

Essa duração pode ser configurada por:

```lua
local RESULT_TIME = 5
```

Durante esse período, o jogo pode mostrar:

```text
🏆 KILLER WINS
```

ou:

```text
🏆 SURVIVORS WIN
```

Depois disso, o sistema prepara os jogadores para a próxima partida.

---

## 🔄 11. Respawn

Depois que a rodada termina, os jogadores precisam voltar para um estado seguro.

O sistema pode:

1. Remover o personagem da rodada.
2. Restaurar o jogador.
3. Criar um novo personagem.
4. Teleportar o jogador para o Lobby.
5. Preparar o próximo round.

Fluxo:

```text
Round terminou
      ↓
Resultado
      ↓
Respawn
      ↓
Teleport para Lobby
      ↓
Aguardar jogadores
      ↓
Novo Round
```

---

## ⏱️ Sistema de Timer

O sistema também pode enviar informações do tempo para a interface através de `RemoteEvent`.

Exemplo de estrutura:

```text
ReplicatedStorage
└── RoundTimer
```

O `RoundTimer` pode ser utilizado pelo `LocalScript` da interface para atualizar um `TextLabel`.

Por exemplo:

```text
Timer
│
├── Intermission
├── Countdown
└── Round
```

Assim o jogador consegue acompanhar o estado atual da partida.

---

## 📡 Comunicação entre servidor e cliente

O sistema utiliza `RemoteEvents` para comunicar informações do servidor para a interface do jogador.

Exemplo:

```text
ReplicatedStorage
├── RoundTimer
└── AnunciarKiller
```

### `RoundTimer`

Responsável pelas informações relacionadas ao timer.

### `AnunciarKiller`

Pode ser utilizado para informar aos jogadores quem foi escolhido como Killer.

Exemplo:

```text
👹 THE KILLER IS...

        PLAYER_NAME
```

---

## 🧩 Estrutura geral do sistema

A lógica completa pode ser resumida assim:

```text
┌─────────────────────┐
│       LOBBY         │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│  MIN_PLAYERS OK?    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│     INTERMISSION    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   ESCOLHER KILLER   │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ PREPARAR PERSONAGENS│
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│   ENTREGAR TOOLS    │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│      TELEPORT       │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│    ROUND COMEÇA     │
└──────────┬──────────┘
           ↓
      ┌────┴────┐
      ↓         ↓
  KILLER     SURVIVORS
   VENCE       VENCEM
      └────┬────┘
           ↓
┌─────────────────────┐
│      RESULTADO      │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│       RESPAWN       │
└──────────┬──────────┘
           ↓
        LOBBY
```

---

## ⚙️ Principais configurações

As principais configurações do sistema ficam no início do script:

```lua
local MIN_PLAYERS = 2

local INTERMISSION = 30

local START_COUNTDOWN = 5

local ROUND_TIME = 120

local RESULT_TIME = 5

local USE_KILLER_CHANCE = true

local KILLER_CHANCE_INCREMENT = 10

local KILLER_MAX_CHANCE = 100
```

Alterando esses valores, é possível personalizar a duração e o comportamento das partidas sem precisar modificar toda a lógica do sistema.

---

## 💡 Resumo

O **System-killer-2.0** funciona como um ciclo contínuo:

```text
Lobby
 ↓
Intermission
 ↓
Escolha do Killer
 ↓
Personagens
 ↓
Tools
 ↓
Teleport
 ↓
Round
 ↓
Vitória
 ↓
Resultado
 ↓
Respawn
 ↓
Lobby
```

Essa arquitetura permite adicionar futuramente novos **Killers, Survivors, Tools, habilidades, mapas, sistemas de moedas, XP, níveis e outras mecânicas** sem precisar reconstruir todo o sistema.

> 💡 **Dica:** se você estiver modificando o sistema, mantenha as etapas do round separadas. Isso facilita bastante a manutenção e evita que uma alteração no sistema de respawn quebre o timer ou a escolha do Killer.


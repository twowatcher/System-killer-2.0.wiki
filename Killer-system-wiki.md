```
     __  __         __  __         __  __
    /\ \/\ \       /\ \/\ \       /\ \/\ \
    \ \ \_\ \      \ \ \_\ \      \ \ \_\ \
     \ \  _  \      \ \  _  \      \ \  _  \
      \ \_\ \_\      \ \_\ \_\      \ \_\ \_\
       \/_/\/_/       \/_/\/_/       \/_/\/_/

          ⠀⠀⠀⣀⣀⣀⣀⣀⠀⠀⠀
        ⠀⣠⣶⣿⣿⣿⣿⣿⣿⣶⣄⠀
       ⢰⣿⣿⣿⡿⠿⠿⢿⣿⣿⣿⡆
       ⣿⣿⣿⠃⠀⠀⠀⠀⢹⣿⣿⣿
       ⢿⣿⣿⣦⣄⠀⠀⣠⣴⣿⣿⡿
        ⠙⢿⣿⣿⣿⣿⣿⣿⡿⠋
           ⠈⠛⠿⠿⠛⠁

        S Y S T E M   K I L L E R
```

# Bem-vindo(a) à Wiki do System-killer-2.0! 👋

Se você chegou até aqui, quer criar um jogo assimétrico no Roblox (tipo aqueles onde 1 jogador é o Killer e o resto são Survivors) e quer usar nossos scripts como base. Você está no lugar certo — essa página vai te guiar do zero até rodar sua primeira rodada.

---

## Introdução

Olá! Se você está aqui, é provavelmente por causa dos meus scripts em Luau.

Eu sempre achei difícil criar um jogo, até eu descobrir o Roblox Studio e o Studio Lite — provavelmente o studio mais fácil do mundo.

O **Killer System** foi criado para o meu próprio jogo, e deu mais trabalho do que eu imaginava. Aproveitando todo esse detalhe, decidi publicar ele — acho que isso vai ajudar bastante vocês!

---

## Como instalar

### Os códigos estão em "Code"!

Vá até a aba **Code** e pegue lá os scripts, já com tutorial rápido e simples de como usar.

### Por favor, se for usar o código, não tire nossos nomes ou créditos.

Deu trabalho pra fazer, então eu mereço os créditos, né? 😄

---

## Passo a passo rápido

Antes de colar os scripts, monte essa estrutura no seu jogo — sem ela, nada funciona:

### 1. Personagens (`ServerStorage`)

```
ServerStorage
└── Personagens
    ├── Sobreviventes
    │   └── (Models dos survivors — precisam ter Humanoid e HumanoidRootPart)
    └── Assassinos
        └── (Models dos killers — mesma regra)
```

### 2. Spawns (`Workspace`)

```
Workspace
└── Spawns
    ├── Survivors    (ou "Sobreviventes")
    ├── Killer       (ou "Assassino")
    └── Lobby        (opcional, pra onde volta depois da rodada)
```

Cada pasta precisa ter pelo menos uma `Part` dentro — é onde o sistema teleporta os jogadores.

### 3. Script principal

Pegue o script do Killer System na aba **Code** e coloque dentro de:

```
ServerScriptService
```

### 4. GUI do timer (opcional)

Se quiser mostrar o cronômetro na tela, crie um `ScreenGui` com um `TextLabel` chamado **"Timer"** dentro, e coloque o LocalScript do timer (também na aba **Code**) como **irmão** desse TextLabel — não como filho dele.

### 5. Teste

No Studio, use **Test > Clients and Servers** com pelo menos 2 jogadores simulados, e acompanhe o **Output** — cada mudança de estado da rodada aparece lá (`[KILLER] Estado: ...`), o que ajuda muito a achar onde algo travou, se travar.

---

## Problemas comuns

- **Spawn não encontrado**: confira se os nomes das pastas em `Workspace.Spawns` batem certinho.
- **Personagem não troca**: confira se os Models têm `Humanoid` e `HumanoidRootPart`.
- **Rodada nunca começa**: confira o número mínimo de jogadores (`MIN_PLAYERS`) e se o script está em `ServerScriptService`.

---

Qualquer dúvida, abre uma issue. E de novo: créditos sempre, por favor. 🖤
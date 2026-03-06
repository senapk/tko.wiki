# Gamificando quests e habilidades

## Visão geral

As **quests** podem declarar duas informações importantes:

1.  **quais habilidades são trabalhadas**
2.  **quais quests precisam ser concluídas antes**

Essas informações são definidas diretamente no cabeçalho da missão
utilizando comentários Markdown e links internos.

Esse formato tem duas vantagens importantes:

-   mantém o arquivo **legível para humanos**
-   permite que o **VSCode atualize automaticamente as referências**
    quando títulos são renomeados

------------------------------------------------------------------------

## Definição de habilidades

As habilidades são declaradas usando a sintaxe:

    <!-- +habilidade:valor -->

Onde:

-   `+` indica que a quest **contribui para uma habilidade**
-   `habilidade` é o identificador da habilidade
-   `valor` define o **peso ou pontuação** associada

### Exemplo

    ### Missão: Operações <!-- +basic:1 -->

Isso indica que as tarefas dessa missão trabalham a habilidade `basic`
com peso `1`.

Uma mesma missão pode contribuir para várias habilidades:

    ### Missão: Listas <!-- +arrays:1 +loops:1 -->

------------------------------------------------------------------------

## Definição de dependências entre quests

Dependências são declaradas utilizando **links Markdown internos**.

Sintaxe:

    [](#slug-da-missao)

Isso indica que a missão atual depende da missão referenciada.

### Exemplo

    ### Missão: Seleção 1 <!-- +if_else:1 --> [](#missão-operações)

Nesse caso:

-   a missão trabalha a habilidade `if_else`
-   a missão **Operações** deve ser concluída antes

------------------------------------------------------------------------

## Exemplo completo

    ### Missão: Operações <!-- +basic:1 -->

    ### Missão: Seleção 1 <!-- +if_else:1 --> [](#missão-operações)

    ### Missão: Seleção 2 <!-- +if_else:1 --> [](#missão-seleção-1)

    ### Missão: Repetição 1 <!-- +for:1 --> [](#missão-seleção-1)

    ### Missão: Repetição 2 <!-- +for:1 --> [](#missão-repetição-1)

Esse conjunto define o seguinte grafo de progressão:

    Operações
       ↓
    Seleção 1
       ↓
    Seleção 2
       ↓
    Repetição 1
       ↓
    Repetição 2

------------------------------------------------------------------------

## Benefícios desse modelo

Essa abordagem oferece várias vantagens:

-   dependências **claras e visíveis no README**
-   fácil edição manual
-   compatível com Markdown padrão
-   atualização automática de referências no VSCode
-   permite construir **grafos de progressão de aprendizado**

Além disso, o sistema pode usar essas relações para:

-   desbloquear quests conforme o progresso
-   calcular domínio de habilidades
-   sugerir próximas atividades ao aluno

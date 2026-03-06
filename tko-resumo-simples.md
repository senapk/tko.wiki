# tko-resumo-simples

# tko-resumo-simples

## Visão Geral

O **tko** é uma ferramenta open source para prática de programação que
funciona no terminal (CLI/TUI) e permite que estudantes resolvam tarefas
em seu próprio ambiente de desenvolvimento (editor ou IDE).

A proposta central não é apenas verificar se o código final funciona,
mas **acompanhar o processo de aprendizagem**, registrando tentativas,
erros, execuções de testes e evolução do código.

O sistema é **local-first**, distribuído via repositórios Git e pode ser
utilizado gratuitamente por qualquer pessoa ou instituição.

------------------------------------------------------------------------

## Objetivo Educacional

A ferramenta foi criada para estimular:

-   prática deliberada em programação
-   aprendizado por tentativa e erro
-   feedback imediato com testes automatizados
-   reflexão do aluno sobre sua própria solução

Diferente de muitas plataformas que analisam apenas a resposta final, o
tko registra **todo o processo de construção da solução**.

------------------------------------------------------------------------

## Como Funciona

O aluno trabalha em um workspace local e usa o terminal para acessar a
interface da ferramenta.

Fluxo típico:

    abrir workspace
    ↓
    iniciar tko
    ↓
    selecionar tarefa
    ↓
    editar código no editor
    ↓
    executar testes
    ↓
    analisar resultado
    ↓
    repetir até resolver

Durante esse processo o sistema registra interações relevantes.

## Gamificação

O sistema inclui elementos de gamificação para incentivar o progresso:

-   pontuação por tarefa
-   habilidades associadas
-   níveis de dificuldade

O aluno pode acompanhar seu progresso em cada habilidade.

Exemplo:

    loops        ███████░░░ 70%
    strings      █████████░ 90%
    recursão     ██░░░░░░░░ 20%

------------------------------------------------------------------------

## Registro do Processo de Aprendizagem

O tko registra dois tipos de eventos:

**Eventos de execução**

registrados quando o aluno executa o código:

    run
    tests_passed: 5
    tests_failed: 3

**Eventos de atividade**

registram apenas interação, sem armazenar código:

    edit_activity
    lines_changed: 4

Isso permite acompanhar o progresso mantendo baixo volume de dados.

------------------------------------------------------------------------

## Evolução da Solução

Os diffs das execuções são armazenados incrementalmente, permitindo
reconstruir toda a evolução do código.

Exemplo de progressão:

    0/10 testes
    3/10 testes
    7/10 testes
    10/10 testes

Também é possível gerar um **replay da resolução da tarefa** para
analisar o processo de aprendizado.

------------------------------------------------------------------------

## Integração com GitHub

O sistema funciona integrado com:

-   Git
-   GitHub
-   GitHub Classroom

Fluxo típico:

    professor cria atividade no GitHub Classroom
    ↓
    alunos recebem repositórios
    ↓
    tarefas são resolvidas localmente
    ↓
    tko registra interações
    ↓
    alunos fazem commits e push
    ↓
    professor analisa o histórico

------------------------------------------------------------------------

## Ambiente de Desenvolvimento

O aluno utiliza seu editor ou IDE preferido, como:

-   VSCode
-   Vim
-   Emacs
-   PyCharm
-   Neovim

O tko funciona como **orquestrador do fluxo de aprendizagem**, não como
editor.

Também funciona bem em ambientes como **GitHub Codespaces**.

------------------------------------------------------------------------

## Vantagens do Modelo

Comparado a plataformas baseadas em navegador, o tko:

-   usa o ambiente real de desenvolvimento
-   executa testes localmente
-   não exige servidores dedicados
-   é facilmente escalável

Arquitetura simples:

    terminal + editor + git

------------------------------------------------------------------------

## Acessibilidade

Por ser open source e distribuído via Git, o sistema permite criar
ambientes de aprendizagem gratuitos para:

-   escolas
-   universidades
-   cursos independentes
-   autoestudo

------------------------------------------------------------------------

## Posicionamento

O tko pode ser descrito como:

**Terminal-based deliberate practice environment for programming**

ou

**Local-first programming learning platform**

------------------------------------------------------------------------

## Diferencial

O principal diferencial do tko é registrar **como o aluno constrói a
solução**, e não apenas se a solução final está correta.

Isso permite:

-   observar o processo de aprendizagem
-   identificar padrões de resolução
-   analisar dificuldades conceituais
-   gerar feedback pedagógico mais rico

------------------------------------------------------------------------

## Resumo

O tko combina:

-   prática deliberada
-   testes automatizados
-   execução local
-   gamificação
-   análise do processo de aprendizagem

criando um ambiente poderoso e acessível para ensino de programação.

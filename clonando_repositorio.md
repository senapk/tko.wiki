# Clonando o seu repositório da disciplina

Na disciplina, você provavelmente vai criar repositórios no GitHub para armazenar e versionar seus códigos. Para trabalhar localmente no seu computador, você precisará clonar esses repositórios.

Dentro desses repositórios, você vai criar uma pasta de trabalho do tko, onde você vai desenvolver suas atividades. A inicialização dessa pasta deverá ser feita de acordo com a atividade que vai ser desenvolvida (POO, FUP ou ED).

Vou dar um exemplo de organização genérica para o seu sistema de arquivos se estiver trabalhando numa pasta chamada `Projetos` dentro do seu diretório pessoal:

```txt
├── projetos/
│   ├── rep-git-bloco-a/
│   │   └── tasks/
│   ├── rep-git-bloco-b/
│   │   └── tasks/
│   └── rep-git-bloco-c/
│       └── tasks/
```

Seu fluxo de trabalho deve ser algo como:

```bash
# entra na sua pasta pessoal
cd projetos

# baixa o seu repositório do github do bloco
git clone https://github.com/algumacoisa/rep-git-bloco-a

# entra no repositório
cd rep-git-bloco-a 

# cria sua pasta de tarefas do tko
tko init -f tasks -r poo

# abre sua pasta de tarefas
tko open tasks
```

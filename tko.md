# Test Kit Operations (TKO)

O TKO é uma ferramenta de linha de comando, desenvolvida pelo professor [David Sena](https://github.com/senapk), voltada para testes automatizados em programação. Através dele é possivel realizar testes em várias linguagens de programação e em vários formatos. Ele está integrado com os repositórios de atividades das disciplinas de programação da UFC de Quixadá permitindo baixar atividades já com testes integrados.

## Instalando o `TKO`

Caso tenha seguido todas as etapas deste guia, para instalar o TKO será apenas necessário executar o seguinte comando em seu terminal:

```bash
pipx install tko
```

E pronto! o TKO já está pronto para uso!

---

Alguns comandos úteis do TKO são:

```bash
pipx upgrade tko ## Atualiza o tko para sua versão mais recente 
mkdir pasta ## Cria uma pasta nova onde você irá criar o repositório do tko
cd pasta ## Entra na pasta criada
tko init ## Inicializa um repositório do tko vazio
tko remote add fup @fup ## Adiciona o repositório remoto de nome fup para o link padrão do repositório de fup de Quixadá
tko open ## Abre o repositório interativamente
## sempre que quiser reabrir seu repositório do tko, basta entrar na pasta do repositório e executar o comando tko open
```

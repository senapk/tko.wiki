# Windows 11

Guia para configuração de ambiente Windows para aulas de Fundamentos de Programação (FUP)

**Sumário**

[1. Visual Studio Code](https://github.com/Henriwi-MS/Config-guide/blob/main/Windows%2011.md#1-visual-studio-code)

[2. Ferramenta Git](https://github.com/Henriwi-MS/Config-guide/blob/main/Windows%2011.md#2-ferramenta-git)

[3. Python](https://github.com/Henriwi-MS/Config-guide/blob/main/Windows%2011.md#3-python)

[4. Clonando seu repositório](https://github.com/Henriwi-MS/Config-guide/blob/main/Windows%2011.md#4-clonando-seu-reposit%C3%B3rio)

[5. Test Kit Operations (TKO)](https://github.com/Henriwi-MS/Config-guide/blob/main/Windows%2011.md#5-test-kit-operations-tko)

## 1. Visual Studio Code  

O Visual Studio Code (VS Code) é um editor de código fonte utilizado por programadores para escrever, editar depurar e organizar projetos de software em diversas linguagens.  

### **1.1 Instalando o VS Code**

1. Acesse: [Visual Studio Code Download](https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user)
2. Execute o instalador
3. Siga as instruções do instalador

   **Atenção!:** certifique-se de que as duas últimas opções estão marcadas, elas te pouparão muito trabalho no futuro.

   ![vsc](https://github.com/Henriwi-MS/Config-guide/blob/main/Images/VSC.jpg)

4. Reinicie o seu computador

Agora você já possui o VS Code de forma funcional em seu computador

## 2. Ferramenta Git

O Git é um sistema de controle de versão, usado principalmente para gerenciar o código-fonte de projetos de software, permitindo que você acompanhe todas as mudanças feitas em arquivos ao longo do tempo, facilitando a colaboração com outras pessoas e a reversão de erros.

### **2.1 Instalando o Git**  

1. Acesse: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Execute o instalador e siga as opções padrão (pode aceitar tudo como vem).

Ponto! A instalação do git foi concluida e agora você possui o terminal bash.

---

### **2.2 Configurando o Git**

Essa etapa de configuração serve para identificar suas ações no repositório (commits, etc.).

**No terminal (Git bash):**

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@example.com"
```

---

### **2.3 Chave SSH**  

A chave SSH (Secure Shell) serve como uma forma segura de autenticação entre seu computador e o GitHub, sem que você precise digitar seu usuário e senha toda vez que fizer alguma interação utilizando o git ou clonar para sua máquina algum repositório de acesso restrito.  

Aqui estaremos gerando uma chave SSH e adicionando a sua conta do Github.

**No terminal (Git Bash):**

```bash
ssh-keygen -t ed25519 -C "seuemail@example.com"
```

- Caso queira guardar sua chave SSH em outro arquivo, você pode direcionar para o local dele, caso contrário você pode apenas apertar **enter** para gerar um arquivo padrão.

- Você pode gerar uma **senha** para sua chave SSH. Caso não queira configurar uma senha, pode simplesmente apertar **enter** para continuar sem senha.

**Depois:**

```bash
cat ~/.ssh/id_ed25519.pub
```

- Copie a chave gerada em seu terminal bash.

- Entre nas configurações de chave SSH e GPG com sua conta do Github: [https://github.com/settings/keys](https://github.com/settings/keys).

- Aperte em **New SSH key** na direita.

- Adicione um título para sua chave e coloque a chave gerada no terminal bash no espaço livre abaixo.

- Aperte em **Add SSH key**.

E pronto, você já conseguiu gerar e adicionar sua chave SSH a sua conta do Github, autenticando sua máquina!  

## 3. Python

Python é uma linguagem de programação de alto nível, conhecida por sua sintaxe simples e legível. É muito usada em áreas como desenvolvimento web, automação, análise de dados, inteligência artificial e ciência de dados.

### Instalando o Python

1. Acesse o site oficial: [https://www.python.org/downloads/release/python-3133/](https://www.python.org/downloads/release/python-3133/)

2. Faça download do instalador de acordo com a arquitetura do seu computador (32 bits ou 64 bits).

3. Execute o instalador

   **Atenção!:** Certifique-se de marcar as duas opções da parte inferior, elas te pouparão um grande trabalho no futuro.

   ![Python](https://github.com/Henriwi-MS/Config-guide/blob/main/Images/image.png)

4. Aperte em **"Install Now"**

5. Aguarde a instalação terminar e aperte em **"Close"**.

Agora você já possui a linguagem Python instalada na sua máquina junto do gerenciador de pacotes (pip).

---

Você pode verificar se a instalação foi bem sucedida através do terminal utilizando o seguinte comando:

```bash
py --version
```

Você deve receber como retorno algo como:

```bash
Python 3.13.3
```

---

### Instalando o ``pipx``

O pipx é uma ferramenta do ecossistema Python usada para instalar e rodar aplicativos Python de linha de comando (como o TKO) de forma isolada.

Para sua instalação você pode executar os seguintes comandos em seu terminal:

```bash
py -m pip install --upgrade pip
py -m pip install --user pipx
py -m pipx ensurepath
```

Depois feche e reabra o terminal.

---

Você pode verificar se a instalação foi bem sucedida executando o seguinte comando no terminal:

```bash
py -m pipx --version
```

Você deve obter como retorno algo como

```bash
1.7.1
```

---

Agora o Python já está 100% pronto para uso!

## 4. Clonando seu repositório

Caso você queira clonar seu repositório remoto para sua máquina local você pode realizar os seguintes passos:

1. Abra no Github o repositório que você deseja clonar
2. Copie o endereço do repositório

   ![copiando-endereco](https://github.com/Henriwi-MS/Config-guide/blob/main/Images/copiando-endereco.gif)

3. Execute o seguinte comando em seu terminal com o endereço copiado:

   ```bash
   git clone <endereço>
   ```

E pronto! Seu repositório agora está presente de forma local!  

Experimente clonar este repositório para sua máquina!

## 5. [Test Kit Operations (TKO)](https://github.com/senapk/tko)

O TKO é uma ferramenta de linha de comando, desenvolvida pelo professor [David Sena](https://github.com/senapk), voltada para testes automatizados em programação. Através dele é possivel realizar testes em várias linguagens de programação e em vários formatos. Ele está integrado com os repositórios de atividades das disciplinas de programação da UFC de Quixadá permitindo baixar atividades já com testes integrados.

### Instalando o ``TKO``

Caso tenha seguido todas as etapas deste guia, para instalar o TKO será apenas necessário executar o seguinte comando em seu terminal:

```bash
pipx install tko
```

E pronto! o TKO já está pronto para uso!

---

Alguns comandos úteis do TKO são:

```bash
pipx upgrade tko ## Atualiza o tko para sua versão mais recente 
tko init --remote [poo || fup || ed] ## Inicia um novo repositório
tko open <pasta_do_repositório> ## Abre um repositório já criado
```

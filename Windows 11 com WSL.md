# Windows 11 com WSL

## WSL (Windows Subsystem for Linux)

O WSL (Windows Subsystem for Linux) é um recurso do Windows que permite rodar uma distribuição Linux (como Ubuntu) diretamente dentro do Windows, 
sem precisar de máquina virtual ou dual boot.

Neste guia mostrarei como habilitar o WSL no Windows e instalar uma distribuição Linux.

## 1. Instalando WSL

Para realizar a instalação do WSL será necessário seguir os seguintes passos

1.  Abra o terminal **PowerShell como Administrador**.

2. Digite o comando abaixo e aperte Enter:
    ```powershell
    wsl --install
    ```
    Esse comando instala o WSL2 com a distribuição Ubuntu por padrão.
3. **Reinicie** seu computador após a instalação.

4. Abra e configure o Ubuntu
- Na primeira vez que abrir o Ubuntu, ele vai pedir para criar um nome de usuário e senha Linux. Pode ser qualquer um (não precisa ser igual ao do Windows).

## 2. Configurações extras

Verificando atualizações

Abra o terminal Ubuntu (digite "Ubuntu" no menu Iniciar) e execute:
```bash
sudo apt update
sudo apt upgrade -y
```

## 3. Visual Studio Code  

O Visual Studio Code (VS Code) é um editor de código fonte utilizado por programadores para escrever, editar depurar e organizar projetos de software em diversas linguagens.  

### **3.1 Instalando o VS Code**

1. Acesse: [Visual Studio Code Download](https://code.visualstudio.com/sha/download?build=stable&os=win32-x64-user)
2. Execute o instalador
3. Siga as instruções do instalador

   **Atenção!:** certifique-se de que as duas últimas opções estão marcadas, elas te pouparão muito trabalho no futuro.

   ![vsc](Config-guide\Images\VSC.jpg)

4. Reinicie o seu computador

Agora você já possui o VS Code de forma funcional em seu computador

### **3.2 Instalando a extensão "WSL" no VS Code**

Para que seja possível editar arquivos diretamente dentro do Linux (WSL) utilizando a interface do VS Code será necessário instalar uma extensão.

1. Abra o VS Code 
2. Vá em **Extensões (Ctrl+Shift+X)** 
3. Pesquise por: **"Remote - WSL"** 
4. Instale a extensão.

Pronto! Agora é possível utilizar a interface do VS Code dentro do WSL

### 3.3 **Como usar o VS Code com WSL**

**Via terminal:**
No Ubuntu (WSL), digite:
```bash
code .
```
Isso abrirá o VS Code já conectado ao ambiente Linux.

Caso esse comando dê erro, talvez precise instalar o suporte ao VS Code com:
```bash
sudo apt install code
```

**Via VS Code:** 
- Abra o **"Remote Host"** no canto inferior esquerdo do seu VS Code
- Escolha a opção **"Connect to WSL"**

#### Como o WSL executa uma distribuição do Linux (Ubuntu), as próximas etapas deste guia serão feitas a partir do guia do Ubuntu. Onde serão feitas as configurações de Git e instalação do TKO.

Aperte **[aqui]()** para ser redirecionado ao guia do Ubuntu.

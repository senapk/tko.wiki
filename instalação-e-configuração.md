# instalação/visão-geral

Escolha seu sistema operacional e siga os passos para configurar seu ambiente de desenvolvimento:

- Windows usando WSL (Recomendado se você estiver no windows)
  - [[wsl]]
  - [[windows-vscode]]
  - [[vscode-wsl]]
  - Agora você já possui o Ubuntu rodando na sua máquina.
  - Você pode configure o [[linux-git]], o [[pipx]] e o [[tko]] da mesma forma que no Linux
- Linux (Ubuntu, Arch, Fedora, etc) (Recomendado)
  - [[linux-vscode]]
  - [[linux-git]]
  - [[pipx]]
  - [[tko]]
- Windows usando Python Nativo (Funciona, mas não recomendado, pois a vida no WLS é muito melhor)
  - [[windows-vscode]]
  - [[windows-git]]
  - [[windows-python]]
  - [[pipx]]
  - [[tko]]

## Instalando compiladores e interpretadores de linguagens de programação

Vou deixar aqui apenas os comandos para instalação no LINUX Nativo ou via WSL. Para o windows, recomendo procurar no google como instalar cada linguagem. Depois de instalar as linguagens, não esqueça de configurar o PATH do seu sistema para reconhecer os comandos de cada linguagem no terminal.

### Java no Linux / WSL

```bash
# instalando o JDK e JRE
sudo apt install default-jre default-jdk -y
code --install-extension redhat.java

# reinicie o terminal e teste a instalação
java -version
javac -version
``` 

### Go no Linux / WSL

```bash
curl -fsSL https://go.dev/dl/go1.26.0.linux-amd64.tar.gz -o ~/go.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf ~/go.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.profile
code --install-extension golang.Go

# reinicie o terminal e teste a instalação
go version
```


### Typescript no Linux / WSL
```bash
sudo apt install nodejs npm -y
sudo npm install -g typescript esbuild

# Dê o comando abaixo na sua pasta de usuário ou na sua pasta de projeto
npm install --save-dev @types/node readline-sync

# reinicie o terminal e teste a instalação
tsc --version
npx esbuild --version

# Vamos testar agora a leitura síncrona
echo "console.log('Digite algo:'); const input = require('readline-sync').question(); console.log('Você digitou: ' + input);" > test.ts
npx esbuild test.ts  --outfile=test.js --format=cjs --log-level=error
node test.js
```
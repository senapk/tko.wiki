# WSL (Windows Subsystem for Linux)

O WSL (Windows Subsystem for Linux) é um recurso do Windows que permite rodar uma distribuição Linux (como Ubuntu) diretamente dentro do Windows, 
sem precisar de máquina virtual ou dual boot.

Neste guia mostrarei como habilitar o WSL no Windows e instalar uma distribuição Linux.

## Instalando WSL

Para realizar a instalação do WSL será necessário seguir os seguintes passos

- Abra o terminal **PowerShell como Administrador**.
- Digite o comando abaixo e aperte Enter:

```powershell
wsl --install
```

Esse comando instala o WSL2 com a distribuição Ubuntu por padrão.

- **Reinicie** seu computador após a instalação.
- Abra e configure o Ubuntu
- Na primeira vez que abrir o Ubuntu, ele vai pedir para criar um nome de usuário e senha Linux. Pode ser qualquer um (não precisa ser igual ao do Windows).

## Configurações extras

Verificando atualizações

Abra o terminal Ubuntu (digite "Ubuntu" no menu Iniciar) e execute:

```bash
sudo apt update
sudo apt upgrade -y
```

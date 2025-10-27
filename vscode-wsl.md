# Configurando a extensão "WSL" no VS Code

Para que seja possível editar arquivos diretamente dentro do Linux (WSL) utilizando a interface do VS Code será necessário instalar uma extensão.

1. Abra o VS Code
2. Vá em **Extensões (Ctrl+Shift+X)**
3. Pesquise por: **"Remote - WSL"**
4. Instale a extensão.

Pronto! Agora é possível utilizar a interface do VS Code dentro do WSL

## 3.3 **Como usar o VS Code com WSL**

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

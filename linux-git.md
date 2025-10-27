# Git no Ubuntu

## Instale o git

```bash
sudo apt update
sudo apt install git -y
```

## 🧩 1. Gerar a chave

```bash
ssh-keygen -t ed25519 -C "seu_email@github.com"
```

> Se o sistema não suportar `ed25519`, use:
>
> ```bash
> ssh-keygen -t rsa -b 4096 -C "seu_email@github.com"
> ```

Quando pedir o caminho, apenas pressione **Enter** (gera em `~/.ssh/id_ed25519`).

---

## 🔐 2. Iniciar o agente SSH

```bash
eval "$(ssh-agent -s)"
```

---

## ➕ 3. Adicionar a chave ao agente

```bash
ssh-add ~/.ssh/id_ed25519
```

---

## 📋 4. Copiar a chave pública

```bash
cat ~/.ssh/id_ed25519.pub
```

Copie o conteúdo exibido.

---

## 🌐 5. Registrar no GitHub

1. Vá em **GitHub → Settings → SSH and GPG keys → New SSH key**
2. Cole a chave copiada.
3. Dê um nome (ex: *Linux laptop*).

---

## ✅ 6. Testar a conexão

```bash
ssh -T git@github.com
```

Se aparecer algo como:

```txt
Hi username! You've successfully authenticated...
```

está tudo certo.

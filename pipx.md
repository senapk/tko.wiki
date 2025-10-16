# Instalando o ``pipx``

O pipx é uma ferramenta do ecossistema Python usada para instalar e rodar aplicativos Python de linha de comando (como o TKO) de forma isolada.

Para sua instalação você pode executar os seguintes comandos em seu terminal:

```bash
python -m pip install --upgrade pip
python -m pip install --user pipx
python -m pipx ensurepath
```

Depois feche e reabra o terminal.

---

Você pode verificar se a instalação foi bem sucedida executando o seguinte comando no terminal:

```bash
python -m pipx --version
```

Você deve obter como retorno algo como

```bash
1.7.1
```

---

Agora o Python já está 100% pronto para uso!

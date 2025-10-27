# Ferramenta Git

O Git é um sistema de controle de versão, usado principalmente para gerenciar o código-fonte de projetos de software, permitindo que você acompanhe todas as mudanças feitas em arquivos ao longo do tempo, facilitando a colaboração com outras pessoas e a reversão de erros.

## 1. Instalando o Git

1. Acesse: [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. Execute o instalador e siga as opções padrão (pode aceitar tudo como vem).

Ponto! A instalação do git foi concluida e agora você possui o terminal bash.

---

## 2. Configurando o Git

Essa etapa de configuração serve para identificar suas ações no repositório (commits, etc.).

**No terminal (Git bash):**

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seuemail@example.com"
```

---

## 3. Chave SSH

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

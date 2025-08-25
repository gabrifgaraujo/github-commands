# 📌 Git & GitHub Cheatsheet em Português

Um guia prático e direto ao ponto com os principais comandos do Git e GitHub, para você nunca mais esquecer no dia a dia de desenvolvimento. 🚀

---
⚙️ Configuração Básica


```bash 
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@example.com"
git config --list
```

Define o nome e e-mail que aparecerão nos commits.

--global significa que vale para todos os repositórios da sua máquina.

git config --list mostra todas as configurações atuais.

📂 Inicialização e Clonagem
```bash 
git init
git clone <url-do-repo>
```

git init → Cria um repositório Git em uma pasta local.

git clone → Copia um repositório já existente do GitHub/GitLab/Bitbucket para sua máquina.

✍️ Trabalhando com Mudanças
```bash 
git add <arquivo>
git add .
git commit -m "Mensagem"
git commit -am "Mensagem"
git commit --amend
```

git add <arquivo> → Seleciona um arquivo para commit.

git add . → Adiciona todos os arquivos alterados.

git commit -m "Mensagem" → Salva as mudanças com uma mensagem.

git commit -am "Mensagem" → Adiciona e comita arquivos já rastreados.

git commit --amend → Edita a mensagem ou adiciona algo ao último commit.

📊 Status e Logs
```bash 
git status
git log
git log --oneline
```

git status → Mostra arquivos modificados, adicionados ou não rastreados.

git log → Histórico completo dos commits.

git log --oneline → Histórico resumido em uma linha por commit.

🌿 Branching & Merging
```bash 
git branch <nome-da-branch>
git checkout <nome-da-branch>
git checkout -b <nova-branch>
git merge <branch>
git rebase <branch>
git branch -d <branch>
```

git branch → Cria uma nova branch.

git checkout → Muda para outra branch.

git checkout -b → Cria e já muda para a branch.

git merge → Junta outra branch à atual.

git rebase → Reaplica commits em cima de outra branch (histórico mais limpo).

git branch -d → Deleta uma branch local.

⚔️ Lidando com Conflitos
```bash 
git diff
git diff <branch1> <branch2>
```

git diff → Mostra as diferenças entre as alterações.

git diff <branch1> <branch2> → Compara duas branches.

Resolvendo conflitos: abra os arquivos, edite os conflitos, depois:
```bash 
git add .
git commit
```
🔄 Desfazendo Mudanças
```bash 
git reset <arquivo>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit-id>
```

git reset <arquivo> → Tira o arquivo da área de staging.

--soft → Volta um commit, mas mantém alterações no staging.

--mixed → Volta um commit e mantém alterações no diretório.

--hard → Apaga totalmente o último commit. ⚠️

git revert → Cria um novo commit que desfaz um commit específico.

📦 Stash (Guardando Alterações Temporárias)
```bash 
git stash
git stash list
git stash pop
git stash apply
git stash clear
```

git stash → Guarda alterações sem precisar comitar.

list → Mostra tudo que foi guardado.

pop → Recupera e remove da lista.

apply → Recupera, mas mantém na lista.

clear → Limpa todos os stashes.

🌍 Repositórios Remotos
```bash 
git remote add origin <url>
git remote -v
git remote set-url origin <nova-url>
git push -u origin <branch>
git pull origin <branch>
git fetch
```

git remote add origin → Conecta repositório local ao remoto.

git remote -v → Lista URLs dos repositórios remotos.

git push -u origin → Envia alterações para o repositório remoto.

git pull → Baixa e mescla alterações do remoto.

git fetch → Baixa alterações sem mesclar.

⚡ Operações Avançadas
```bash 
git cherry-pick <commit-id>
git cherry-pick <inicio>^..<fim>
git tag <nome-tag>
git tag -d <nome-tag>
git reflog
git show <commit-id>
git bisect start
```

cherry-pick → Pega um commit específico e aplica na sua branch.

tag → Marca versões/momentos importantes.

reflog → Histórico completo, inclusive commits “perdidos”.

show → Exibe detalhes de um commit.

bisect → Ajuda a encontrar commits que introduziram bugs.

🔎 Revisando Alterações
```bash 
git show <arquivo>
git diff <commit1> <commit2>
```

show → Mostra alterações em um arquivo específico.

diff → Compara mudanças entre commits.

🧹 Limpando o Repositório
```bash 
git clean -f
git clean -fd
git gc --prune=now
```

Remove arquivos não rastreados e limpa o repositório.

-fd também remove diretórios.

📦 Submódulos & Worktrees
```bash 
git submodule add <repo> <path>
git submodule init
git submodule update
git worktree add <path> <branch>
```

Permite usar sub-repositórios dentro do seu projeto.

worktree → cria uma cópia de uma branch em outra pasta.

🐙 GitHub CLI (Opcional)
```bash 
gh repo create
gh repo clone <url>
gh pr create
gh pr list
gh issue create
```

Facilita integração direta com o GitHub pelo terminal.

📖 Boas Práticas

✅ Commits pequenos e frequentes.
✅ Mensagens de commit claras e descritivas.
✅ Sempre criar branch para novas features.
✅ Resolver conflitos rapidamente.
✅ Usar tags para marcar releases.
✅ Manter a main/master sempre estável.

📌 Exemplo de Fluxo de Trabalho
```bash 
git checkout -b feature/login
# faz alterações
git add .
git commit -m "feat: adiciona tela de login"
git push -u origin feature/login
# abre PR no GitHub
```

🔗 Criado para ser seu guia rápido de Git & GitHub.

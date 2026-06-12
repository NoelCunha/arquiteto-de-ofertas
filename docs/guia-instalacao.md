# Guia de Instalacao — Arquiteto de Ofertas

## Pre-requisitos

1. **Claude Code** instalado na sua maquina
   - [Guia oficial de instalacao](https://docs.anthropic.com/en/docs/claude-code)
   - Funciona no terminal (CLI), VS Code, JetBrains, ou desktop app

2. **Conta Anthropic** com creditos disponiveis
   - A skill usa pesquisa web (WebSearch), entao precisa de acesso a internet

---

## Metodo 1: Instalacao Global (Recomendado)

A skill fica disponivel em TODOS os seus projetos.

### Linux / macOS

```bash
# Clonar o repositorio
git clone https://github.com/NoelCunha/arquiteto-de-ofertas.git

# Copiar para o diretorio global de comandos
cp arquiteto-de-ofertas/arquiteto-de-ofertas.md ~/.claude/commands/

# Verificar
ls ~/.claude/commands/arquiteto-de-ofertas.md
```

### Windows (Git Bash)

```bash
# Clonar o repositorio
git clone https://github.com/NoelCunha/arquiteto-de-ofertas.git

# Copiar para o diretorio global de comandos
cp arquiteto-de-ofertas/arquiteto-de-ofertas.md ~/. claude/commands/

# Verificar
ls ~/.claude/commands/arquiteto-de-ofertas.md
```

### Windows (PowerShell)

```powershell
# Clonar o repositorio
git clone https://github.com/NoelCunha/arquiteto-de-ofertas.git

# Copiar para o diretorio global de comandos
Copy-Item "arquiteto-de-ofertas\arquiteto-de-ofertas.md" "$env:USERPROFILE\.claude\commands\"

# Verificar
Test-Path "$env:USERPROFILE\.claude\commands\arquiteto-de-ofertas.md"
```

---

## Metodo 2: Instalacao por Projeto

A skill fica disponivel apenas no projeto onde foi instalada.

```bash
# Na raiz do seu projeto
mkdir -p .claude/commands
cp caminho/para/arquiteto-de-ofertas.md .claude/commands/
```

---

## Metodo 3: Download Direto

Se nao quer clonar o repositorio inteiro:

```bash
# Baixar apenas o arquivo da skill
curl -o ~/.claude/commands/arquiteto-de-ofertas.md \
  https://raw.githubusercontent.com/NoelCunha/arquiteto-de-ofertas/main/arquiteto-de-ofertas.md
```

---

## Verificando a Instalacao

1. Abra o Claude Code (terminal, VS Code, ou desktop)
2. Digite `/` para ver a lista de skills
3. Procure por `arquiteto-de-ofertas`
4. Se aparecer na lista, esta instalado corretamente

---

## Atualizando

Para atualizar para a versao mais recente:

```bash
# Se clonou o repositorio
cd arquiteto-de-ofertas
git pull origin main
cp arquiteto-de-ofertas.md ~/.claude/commands/
```

Ou baixe novamente com curl (Metodo 3).

---

## Problemas Comuns

### A skill nao aparece na lista

- Verifique se o arquivo esta em `~/.claude/commands/` (global) ou `.claude/commands/` (projeto)
- O nome do arquivo deve ser `arquiteto-de-ofertas.md`
- Reinicie o Claude Code

### Erro de permissao

```bash
chmod 644 ~/.claude/commands/arquiteto-de-ofertas.md
```

### O diretorio commands nao existe

```bash
mkdir -p ~/.claude/commands
```

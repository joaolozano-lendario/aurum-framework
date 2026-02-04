# Deep Mine Setup Guide - DM-20260204-001

> **Batch ID:** DM-20260204-001
> **Created:** 2026-02-04
> **Status:** AGUARDANDO SETUP
> **Custo Total:** $0 (Stack 100% Free)

---

## Overview

Este guia prepara o ambiente para executar o Deep Mine mais ambicioso do AURUM:
- **10 GitHub repos** de alto valor (AI agents, Claude Code ecosystem, MCP)
- **5 topic searches** com radar inteligente (Reddit, HN, Web)
- **Stack MCP 100% free** para maximizar descoberta

---

## Pre-Requisitos

```bash
# Verificar gh CLI (ja deve estar instalado)
gh --version

# Verificar Node.js (necessario para MCPs)
node --version  # Precisa ser >= 18.x

# Verificar npx
npx --version
```

---

## Passo 1: Instalar MCPs Obrigatorios (3 MCPs - FREE)

### 1.1 Reddit MCP
```bash
# Instalar Reddit MCP (sem API key necessaria)
claude mcp add Hawstein/mcp-server-reddit

# OU via npx
npx -y @anthropic-ai/mcp-install Hawstein/mcp-server-reddit
```

**Funcionalidades:**
- Fetch frontpage posts
- Fetch subreddit hot posts
- Get post details
- Get comments

**Subreddits para Deep Mine:**
- r/ClaudeAI
- r/LocalLLama
- r/MachineLearning

---

### 1.2 Hacker News MCP
```bash
# Instalar HN MCP (sem API key necessaria)
claude mcp add paabloLC/mcp-hacker-news

# OU via npx
npx -y @anthropic-ai/mcp-install paabloLC/mcp-hacker-news
```

**Funcionalidades:**
- Get top stories
- Get new stories
- Get story details
- Get comments

---

### 1.3 Playwright MCP (Microsoft Official)
```bash
# Instalar Playwright MCP (sem API key necessaria)
claude mcp add microsoft/playwright-mcp

# OU via npx
npx -y @anthropic-ai/mcp-install microsoft/playwright-mcp
```

**Funcionalidades:**
- Browser automation
- Screenshot pages
- Navigate and interact
- Extract content from dynamic sites

---

## Passo 2: Instalar MCP Opcional (Tavily - FREE tier)

### 2.1 Obter API Key do Tavily (FREE)

1. Acesse: https://tavily.com
2. Crie conta gratuita (sem cartao)
3. Copie sua API key
4. Free tier: **1000 creditos/mes** (renova automaticamente)

### 2.2 Configurar Tavily MCP
```bash
# Definir variavel de ambiente
# Windows PowerShell:
$env:TAVILY_API_KEY = "tvly-sua-api-key-aqui"

# Windows CMD:
set TAVILY_API_KEY=tvly-sua-api-key-aqui

# Linux/Mac:
export TAVILY_API_KEY=tvly-sua-api-key-aqui

# Instalar Tavily MCP
claude mcp add tavily-ai/tavily-mcp

# OU via npx
npx -y @anthropic-ai/mcp-install tavily-ai/tavily-mcp
```

**Funcionalidades:**
- Real-time search
- Extract content
- Map websites
- Crawl pages

---

## Passo 3: Verificar Instalacao

```bash
# Listar MCPs instalados
claude mcp list

# Deve mostrar:
# - Hawstein/mcp-server-reddit
# - paabloLC/mcp-hacker-news
# - microsoft/playwright-mcp
# - tavily-ai/tavily-mcp (se instalou)
```

---

## Passo 4: Testar MCPs

### Teste Reddit MCP
```
# Na sessao Claude Code, tente:
"Busque os top 5 posts de r/ClaudeAI"
```

### Teste HN MCP
```
# Na sessao Claude Code, tente:
"Mostre as top 5 stories do Hacker News sobre AI agents"
```

### Teste Playwright MCP
```
# Na sessao Claude Code, tente:
"Tire um screenshot de https://anthropic.com"
```

---

## Passo 5: Executar Deep Mine

Apos todos os MCPs instalados e testados:

```bash
# Iniciar nova sessao Claude Code
claude

# Executar Deep Mine com manifest
/AURUM:tasks:deep-mine
```

O sistema ira:
1. Carregar o manifest de DM-20260204-001
2. Validar MCPs disponiveis
3. Pedir aprovacao para iniciar
4. Executar mining completo

---

## Troubleshooting

### MCP nao aparece apos instalacao
```bash
# Reiniciar Claude Code
exit
claude
```

### Erro de permissao
```bash
# Rodar como admin (Windows) ou com sudo (Linux/Mac)
```

### Tavily API key nao funciona
```bash
# Verificar variavel de ambiente
echo $TAVILY_API_KEY  # Linux/Mac
echo %TAVILY_API_KEY%  # Windows CMD
$env:TAVILY_API_KEY  # PowerShell
```

---

## Resumo do Stack

| MCP | Custo | API Key | Status |
|-----|-------|---------|--------|
| Reddit | FREE | Nao | [ ] Instalado |
| Hacker News | FREE | Nao | [ ] Instalado |
| Playwright | FREE | Nao | [ ] Instalado |
| Tavily | FREE (1000/mes) | Sim | [ ] Instalado |

**Custo Total: $0**

---

## Apos Setup Completo

1. Marque os MCPs como instalados acima
2. Inicie nova sessao Claude Code
3. Execute `/AURUM:tasks:deep-mine`
4. O sistema carregara o manifest automaticamente

---

*AURUM Deep Mine v2.0*
*"Sleep while your synthetic brain learns"*

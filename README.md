# 🚀 MuleSoft MCP Server com IA (Model Context Protocol)

Este projeto demonstra na prática como integrar **IA (LLMs / Agents)** com **MuleSoft**, utilizando o conceito de **MCP (Model Context Protocol)**.

A ideia central é permitir que um cliente de IA (como o Cursor IDE) interaja com serviços MuleSoft como se fossem *tools*, abrindo caminho para integrações inteligentes e automatizadas.

---

## 🧠 Arquitetura do Projeto

![Arquitetura MCP MuleSoft](/Esquema.png)

### 🔎 Visão Geral

- Cliente IA (Cursor / Agent) se conecta via **SSE (Server-Sent Events)**
- MuleSoft atua como **MCP Server**
- Cada funcionalidade é exposta como uma **Tool**
- Processamento interno via **Flows + DataWeave**
- Respostas retornadas em **JSON estruturado**

---

## 🧩 Tools Disponíveis

| Tool | Descrição |
|------|----------|
| `saldo` | Consulta saldo do cliente |
| `extrato` | Retorna extrato financeiro |
| `contas-pagar` | Lista ou gera contas a pagar |
| `gerar-protocolo` | Cria protocolo de atendimento |
| `listar-operacoes` | Lista operações disponíveis |

---

## ⚙️ Tecnologias Utilizadas

- MuleSoft 4.x
- DataWeave 2.0
- MCP (Model Context Protocol)
- SSE (Server-Sent Events)
- JSON

---

---

## ▶️ Como Executar o Projeto

### 1. Pré-requisitos

- Java 17
- Anypoint Studio
- Mule Runtime configurado
- IDE Cursor (ou outro cliente MCP)

---

### 2. Rodar o projeto

1. Clone o repositório:

```bash
git clone https://github.com/gomesmauricio/sfinance-poc-mcp.git
````
2. Importar o arquivo  ***mcp.json*** da pasta cursor-ai para a IDE Cursor
    



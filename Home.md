# 📊 Testes de Performance com K6

Esta Wiki apresenta uma abordagem **prática** e orientada a **cenários reais** para testes de performance, utilizando **Postman** e **K6**.

As simulações visam validar a **resiliência**, **eficiência** e os **limites operacionais** de APIs e sistemas backend, abordando os principais pontos críticos de uma aplicação:

- ✅ **Fluxo Padrão**: validação do *"caminho feliz"*
- 📦 **Carga via Payload**: impacto de diferentes tamanhos de requisição
- 🔐 **Headers**: comportamento frente a cabeçalhos ausentes ou malformados
- 🧱 **Body**: robustez na estrutura e tipo dos dados enviados
- 🚦 **Rate Limiting**: resposta sob pressão e tentativa de evasão de limites

---

## 📑 Sumário

- [Ferramentas Utilizadas](#-ferramentas-utilizadas)
- [Estrutura dos Testes](#-estrutura-dos-testes)
- [Casos de Teste por Abordagem](#-casos-de-teste-por-abordagem)
  1. [Testes Padrão](#1--testes-padrão--caminho-feliz)
  2. [Testes com Manipulação de Carga via Payload](#2--testes-com-manipulação-de-carga-via-payload)
  3. [Testes de Robustez no Header](#3--testes-de-robustez-no-header)
  4. [Testes de Robustez no Corpo da Requisição](#4--testes-de-robustez-no-corpo-da-requisição)
  5. [Teste de Throttling ou Rate Limiting](#5--teste-de-throttling-ou-rate-limiting)

---

## 🧰 Ferramentas Utilizadas

| Ferramenta | Link |
|-----------|------|
| **K6** - Execução dos testes | [Instalar K6](https://grafana.com/docs/k6/latest/set-up/install-k6/) |
| **Postman** - Análise e estruturação inicial | [Postman](https://www.postman.com/downloads/) |

---

## 🧱 Estrutura dos Testes

Cada tópico é formado pela seguinte estrutura de básica de tópicos:

1. **Análise inicial** das requisições/respostas com **Postman**
2. **Definição da abordagem de teste** (Headers, Body, Payload etc.)
3. **Criação do script de performance** no **K6**
4. **Execução e análise** dos resultados (falhas, gargalos, padrões)
5. **Conclusão técnica** com propostas de melhorias

> **Observação**: nesta Wiki os parâmetros de requisição e resposta são fictícios para fins didáticos.  
> No entanto, os scripts são reais e funcionais, com base em padrões e situações vivenciadas por este que vos fala :p  
> Apesar disso, é possível encontrar boas soluções para testes em [fake REST API](https://github.com/typicode/json-server) pelo github.
---

## 📂 Casos de Teste por Abordagem

---

## 1. ✅ [Testes Padrão](https://github.com/bemarte/Advanced-API-Performance-Tests/wiki/Teste-Padr%C3%A3o) — *"Caminho feliz"*

Teste básico do fluxo principal esperado pela aplicação.

- 📎 Fluxo Ideal com autenticação, payloads válidos e headers corretos.

---

## 2. 📦 [Testes com Manipulação de Carga via Payload](./body-payload)

Análise do comportamento da aplicação com diferentes tamanhos de corpo de requisição.

### 📌 Payload Size Testing
- 🧾 Arquivo de Requisição — 5MB  
- 🧾 Arquivo de Requisição — 50MB  
- 🧾 Arquivo de Requisição — 150MB  

---

## 3. 🔐 [Testes de Robustez no Header](./teste-header)

Verificação de tratamento dos headers HTTP.

### 📌 Tipos de Headers testados
- ❌ Header Faltante  
- ❗ Header Malformado  
- 🛡️ Header Proxy/Security  

---

## 4. 🧱 [Testes de Robustez no Corpo da Requisição](./teste-tam-req)

Validação de entradas anômalas no corpo da requisição.

### 📌 Casos abordados
- 🧩 Campos Extras  
- ❌ JSON Malformado  
- 🔀 Tipos de Dados Incorretos  

---

## 5. 🚦 [Teste de Throttling ou Rate Limiting](./teste-rate-limiting)

Avaliação dos limites impostos pela API e seu comportamento sob pressão.

### 📌 Políticas de Limitação
- HTTP `429 Too Many Requests`

### 📌 Testes com Headers Alternativos
- `X-Forwarded-For`  
- `Client-IP`  
- `Forwarded`

### 🔍 Proxy com Tor *(em construção)*
```bash
k6 run --proxy-socks5 127.0.0.1:9050 script.js

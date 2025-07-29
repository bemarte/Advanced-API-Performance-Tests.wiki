# 🧪 Testes de Performance com K6

Documentação dos testes de performance aplicados via simulações com VUs, iteração, variação de headers e bodies, manipulação de carga, e condições anômalas.

---

## 1. ✅ [Testes de Fluxo Nominal](./fluxo-ideal) ('Caminho feliz')
- Fluxo Ideal (caminho feliz)

---

## 2. 📦 [Testes com Manipulação de Carga via Payload](./body-payload) (Tamanho de Requisição)
### 📌 Payload Size Testing: 5MB, 50MB, 150MB
- Arquivo de Requisição – 5MB
- Arquivo de Requisição – 50MB
- Arquivo de Requisição – 150MB

---

## 3. 🔐 [Testes de Robustez no Header](./teste-header) (Headers Malformados e Omitidos)
### 📌 Verificação de Headers
- Header Faltante
- Header Malformado
- Header Proxy/Segurança

---

## 4. 🧱 [Testes de Robustez no Corpo da Requisição](./teste-tam-req) (Body Incomum ou Inválido)
### 📌 Validação do Corpo da Requisição (Body)
- Body com Campos Extras
- Body Malformado (JSON inválido)
- Body com Tipos Incorretos

---

## 5.🚦[Teste de Throttling ou Rate Limiting](./teste-rate-limiting) (Limites de API)

Avaliação do comportamento da API quando submetida a volume excessivo de requisições, observando:

### 📌 Políticas de limitação: 429
- Análise de respostas das políticas de limitação de api (ex: 429 Too Many Requests)

### 📌 Headers Alternativos:
- Testar vulnerabilidade a falsificação de origem via headers de proxy: `X-Forwarded-For`, `Client-IP`, `Forwarded`

### 🔍 Proxy com Tor (em construção):
- k6: suporte direto ao Tor via `--proxy-socks5 127.0.0.1:9050`.





## Definição

Testes padrão — também chamados de *caminho feliz* — costumam ser os primeiros executados em um cenário de testes de performance.  
Eles simulam o comportamento "esperado" do cliente requisitando à API, avaliando se a resposta do servidor está dentro das expectativas, tanto em estrutura quanto em tempo.

---

### 💡 Dicas para Apressados

Antes de sair testando a API-alvo com scripts de carga, considere os seguintes riscos:

- **Bloqueio do IP** (por excesso de requisições)
- **Derrubada do servidor**, mesmo em ambientes internos
- **Congestionamento de rotas**, afetando outros testes nos ambientes *dev*, *sandbox* ou até mesmo *prod*

Por isso, prefira começar com ferramentas voltadas a **testes unitários de requisições**, como o **Postman**. A ideia é testar requisições de forma isolada, entendendo o comportamento da API antes de simular cenários de carga ou concorrência.

---

## 🎯 Abordagem adotada

Nesta e em outras seções da Wiki, seguimos a ótica dos **testes caixa-preta**. Ou seja, assumimos que o único recurso disponível para análise é:

- A **observação das requisições e respostas**
- As **métricas de tempo e falha** coletadas via **K6**

---

## 🔍 1. Análise Inicial com Postman

O primeiro passo da execução técnica é a análise detalhada das requisições com o **Postman**, visando identificar padrões de comportamento:

Requisição (considere o header abaixo como padrão para os demais exemplos abaixo)  
`POST https://api.exemplo-api-invalido.com.br/login`  
`Request size: 991B = headers: 731B, body: 260B`    
> `accept: application/json, text/plain, */*`  
> `user-agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) Safari/546.66`  
> `origin: https://exemplo-api-invalido.com.br`  
> `referer: https://exemplo-api-invalido.com.br`
```json
{
    "usuario": {
        "email": "email@emailxyz.com.br",
        "senha": "senhaaleatoria"
    }
}
```

Response  
`Status: 200 OK`  
`Tempo de resposta: 534ms`  
`Response size: 561b | headers: 309B, body: 252B`  
```json
{
    "message": "Bem vindo, [nome]!",
    "status": "sucesso",
    "token": "QmVtIHZpbmRvIHBvciBjaGVnYXIgYXF1aSwgYWNobyBxdWUgZXUgdGFtYsOpbSB0ZW50YXJpYSBkZWNvZGlmaWNhciBvIHRva2VuLCBlbnTDo28sIHBhcmFiw6lucyBwb3IgdGVyIGNoZWdhZG8gYXF1aS4gCkFwcm92ZWl0YW5kbyBxdWUgZXN0w6EgYXF1aSwgdGVtIHVtIGRlc2FmaW8gYmVtIGxlZ2FsIGEgc2VndWlyIGRlIGRlY29kaWZpY2HDp8OjbyBkZSBiYXNlNjQsIGRpY2E6IMOpIHVtIHRydXF1ZXppbmhvIGJlbSBhbnRpZ28gcHJhIG1hc2NhcmFyIHVtYSBkZWNvZGlmaWNhw6fDo28gYmFzZTY0OgpLOEdacFJuY2xabmJwOUdkNFZHZA=="
}
```  
> Obs: O motivo de eu ter colocado no header o origin e referer é trazer uma sugestão de análise que não irei discutir aqui, mas é possível fazer alguns testes críticos para ver o comportamento do servidor com modificações nesses dois campos. Veja [aqui!](https://encurtador.com.br/UAI5Y)  
  
### Etapas básicas da análise do teste de api:
1. 




Esse mapeamento evita erros triviais na criação dos testes automatizados e permite simular com fidelidade o cenário real do cliente.

---

## 🧪 Próximos Passos da Estrutura de Teste

Cada abordagem nesta Wiki seguirá a seguinte estrutura técnica:

1. **Análise inicial** no Postman (requisições/respostas)
2. **Definição da abordagem de teste** (Headers, Body, Payload etc.)
3. **Criação do script de performance** no K6
4. **Execução e análise dos resultados** (falhas, gargalos, padrões)
5. **Conclusão técnica** com propostas de melhorias ou alertas

---

> ℹ️ Este é um guia prático baseado em situações reais.  
> Os endpoints e payloads foram adaptados para fins didáticos, mas os scripts são **funcionais** e replicáveis.  
> Consulte também exemplos de APIs públicas em [fake REST APIs](https://github.com/typicode/json-server).

# Chatbot de Temperatura no Telegram (N8N + OpenWeather)

Este projeto implementa um chatbot no Telegram utilizando N8N que informa a temperatura atual de qualquer cidade do Brasil.  
O usuário envia uma mensagem no formato **Cidade,UF,BR** e o bot retorna a temperatura atual consultando a API gratuita do OpenWeather.

---
## 🚀 Funcionalidades
- Recebe mensagens via Telegram.
- Normaliza o texto da cidade (remove acentos, espaços, letras maiúsculas).
- Consulta a API do OpenWeather usando variável de ambiente.
- Extrai e formata a temperatura.
- Retorna mensagem amigável ao usuário.
- Trata erros (cidade inexistente ou formato incorreto).

---
## 📦 Arquivos incluídos no repositório
- `workflow-chatbot-telegram.json` — workflow exportado do N8N.
- `README.md` — este arquivo.

---
## 🛠️ Como importar o workflow no N8N
1. Abra o N8N no navegador.
2. Vá em **Workflows → Import**.
3. Selecione o arquivo `workflow-chatbot-telegram.json`.
4. Confirme a importação.

---
## 🔑 Variáveis de ambiente necessárias
Configure no N8N:

### **OPENWEATHER_API_KEY**
Sua chave da API do OpenWeather.

### **TELEGRAM_BOT_TOKEN**
Token do bot criado no BotFather.

---
## 🤖 Como configurar credenciais no N8N

### Telegram
1. Vá em **Credentials → Telegram API**.
2. Crie uma nova credencial.
3. Insira:
   - **Bot Token**: `{{ $env.TELEGRAM_BOT_TOKEN }}`

### OpenWeather
Não precisa criar credencial — o workflow usa variável de ambiente

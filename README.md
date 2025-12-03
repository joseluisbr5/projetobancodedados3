# 📌 FAQ Inteligente com Banco de Dados Vetorial

### Trabalho Final – Projeto de Banco de Dados  
**Aluno:** José  
**Professor:** Anderson Soares  
**Data:** 03/12/2025  

---

# 🧠 Descrição do Problema

Empresas possuem documentos internos, FAQs e políticas distribuídas de forma desorganizada. Isso dificulta a localização rápida de respostas, especialmente quando o usuário não utiliza exatamente as mesmas palavras presentes nos documentos.

Este projeto implementa um **FAQ Inteligente baseado em busca semântica**, capaz de:

- entender perguntas em linguagem natural;  
- recuperar o trecho mais relevante no banco vetorial;  
- gerar uma resposta final clara usando IA;  
- operar de forma totalmente automatizada no n8n.

---

# 🚀 Tecnologias Utilizadas

- **n8n** – Plataforma de automação do workflow  
- **Supabase Vector** – Banco vetorial (vector(1536))  
- **OpenAI Embeddings – `text-embedding-3-small`**  
- **OpenAI GPT-4.1-mini** – Modelo para gerar respostas  
- **RAG (hybrid_search)** – Recuperação semântica  
- **Character Text Splitter** – Fragmentação dos textos do FAQ  
- **HTTP Request Tool + AI Agent** – Integração do RAG com LLM  

---

# 🎥 Vídeo Demonstrativo

👉 **Insira aqui o link do seu vídeo no YouTube:**  
`https://youtu.be/SEU-LINK-AQUI`

---

# 🛠️ Como Executar o Projeto

## 1. Baixe ou clone o repositório
```bash
git clone https://github.com/SEU-USUARIO/SEU-REPO.git
```

## 2. Importe o workflow no n8n
No n8n:
- Vá em **Workflows**
- Clique em **Import**
- Selecione o arquivo:
  ```
  /workflow/My workflow.json
  ```

## 3. Configure as credenciais
Você precisará configurar:

- **OpenAI API Key**
- **Supabase URL**
- **Supabase Anon/Pub Key**

## 4. Execute o pipeline de ingestão
1. Clique em **Execute Workflow**  
2. O pipeline irá:  
   - carregar o bloco de FAQs  
   - dividir em chunks  
   - gerar embeddings (1536 dimensões)  
   - armazenar no Supabase  

## 5. Teste o FAQ Inteligente
Use o node **When Chat Message Received** e envie perguntas como:

- “A empresa atende aos finais de semana?”  
- “Como pedir a segunda via do boleto?”  
- “Quais são os horários de funcionamento?”  

O RAG fará a busca semântica e o GPT-4.1-mini responderá com base no contexto.

---

# 🖼️ Prints do Funcionamento

Organize imagens na pasta `/prints`, como:

```
/prints
   workflow.png
   embeddings.png
   supabase_insert.png
   chatbot_response.png
```

Sugestões de imagens:
- Fluxo completo no n8n  
- Node de embeddings OpenAI  
- Node de inserção no Supabase  
- Execução real do chatbot  

---

# 📁 Estrutura do Repositório

```
/workflow
   My workflow.json

/docs
   Relatorio Tecnico Banco Vetorial.pdf
   Relatorio Tecnico Banco Vetorial.md

/src
   (opcional)

/prints
   imagens do funcionamento do sistema

/video
   apresentacao.mp4 (opcional)

README.md
```

---

# 🧠 Como Funciona o Sistema (Resumo Rápido)

1. **Ingestão:**  
   O FAQ completo é dividido e transformado em embeddings OpenAI (1536 dims).

2. **Armazenamento:**  
   Os vetores são inseridos no Supabase e indexados em uma tabela vetorial.

3. **Pergunta do usuário:**  
   O usuário envia uma pergunta pelo ChatTrigger.

4. **Busca semântica (RAG):**  
   O embedding da pergunta é comparado aos vetores do banco.

5. **Geração da resposta:**  
   O GPT-4.1-mini usa o contexto e monta a resposta final.

---

# 🏁 Conclusão

Este projeto demonstra:

✔ Uso prático de embeddings OpenAI  
✔ Aplicação de banco vetorial Supabase  
✔ Construção de pipeline n8n (ingestão + consulta)  
✔ RAG para busca semântica  
✔ Chatbot funcional para FAQs reais  

A solução está totalmente alinhada com os requisitos da disciplina e representa uma aplicação moderna de IA e bancos vetoriais no contexto empresarial.

---

# 📚 Referências

- Supabase Vector – Documentação oficial  
- OpenAI Embeddings – text-embedding-3-small  
- OpenAI GPT-4.1-mini  
- n8n Documentation – Workflows e Nodes  

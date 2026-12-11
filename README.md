# 🤖 AI HR — Automatização de Processos Seletivos com IA e NLP

## 📌 Visão Geral do Projeto
O **AI HR** é uma solução de inteligência artificial e Processamento de Linguagem Natural (NLP) desenvolvida para otimizar e dar escala ao processo seletivo da **Liga de Data Science da Unicamp**[cite: 34, 36]. A partir das respostas discursivas e comportamentais preenchidas pelos candidatos no formulário de inscrição, o pipeline realiza o pré-processamento linguístico, gera resumos executivos dos perfis e classifica automaticamente a afinidade de cada candidato com as áreas internas da organização (**RH**, **Projetos**, **Marketing** e **Training**)[cite: 35, 39, 40, 41].

---

## 🎯 Objetivos e Arquitetura do Pipeline
O projeto está estruturado em quatro etapas principais[cite: 37]:

1. **Avaliação de Fit Cultural e Coleta:** Estruturação das respostas objetivas (escala Likert de colaboração, liderança, priorização e trabalho em equipe) e discursivas coletadas via formulário[cite: 35, 37].
2. **Pré-Processamento de Texto (NLP):** Limpeza das respostas abertas utilizando `spaCy` (`pt_core_news_sm`) e `Unidecode` para remoção de acentos, normalização em minúsculas, eliminação de caracteres especiais, remoção de *stopwords* e lematização em português[cite: 35, 39].
3. **Agente de Sumarização de Perfis:** Utilização do modelo **Llama 3.3 (`llama-3.3-70b-versatile`)** via **LangChain** e **API da Groq** para sintetizar as motivações, experiências e competências de cada candidato em um resumo objetivo de até 5 linhas[cite: 35, 40].
4. **Classificação Multidimensional e Ranking Automatizado:** Avaliação de compatibilidade por meio de engenharia de prompts estruturada em JSON, atribuindo uma pontuação de **0 a 100** para cada uma das quatro áreas da Liga, indicando a área principal sugerida e gerando uma justificativa analítica[cite: 35, 41]. Ao final, os resultados são exportados para uma planilha Excel estilizada (`Analise_Candidatos_Visual_Melhorado.xlsx`) com formatação condicional em mapa de calor[cite: 35].

---

## ⚙️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3.10+
* **Processamento de Linguagem Natural (NLP):** `spaCy` (modelo `pt_core_news_sm`), `Unidecode`
* **IA Generativa e Orquestração:** `langchain-openai`, `langchain-core` (integrados ao modelo `llama-3.3-70b-versatile` via API Groq)
* **Manipulação de Dados e Exportação:** `pandas`, `XlsxWriter`
* **Ambiente de Desenvolvimento:** Google Colab / Jupyter Notebook[cite: 35]

---

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/ai-hr.git](https://github.com/seu-usuario/ai-hr.git)
   cd ai-hr
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # No Linux/macOS:
   source venv/bin/activate
   # No Windows:
   venv\Scripts\activate
   ```

3. **Instale as dependências e o modelo linguístico em português:**
   ```bash
   pip install -r requirements.txt
   python -m spacy download pt_core_news_sm
   ```

4. **Configure a chave de API da Groq:**
   Crie um arquivo `.env` na raiz do projeto (não versionado) com a sua chave:
   ```env
   GROQ_API_KEY=sua_chave_api_groq_aqui
   ```

5. **Execute o Notebook:**
   Abra o notebook principal no Jupyter Notebook, VS Code ou Google Colab, aponte para o CSV de respostas dos candidatos e execute as células para gerar os resumos e a planilha final `Analise_Candidatos_Visual_Melhorado.xlsx`[cite: 35].

---

## 👥 Equipe Responsável
* **Gustavo S. B. Vieira** *(Responsável pelo Projeto)*
* **Isaque Yikang Chen**
* **Jomas**
* **Sarah Tavares Nogueira Cabral**
* **Tammy Kojima**
* **Viga**[cite: 34, 35, 36]

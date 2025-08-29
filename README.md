# Sistema RAG (Retrieval-Augmented Generation) com Avaliação de Embeddings

Este projeto implementa um sistema RAG para demonstrar como diferentes modelos de embeddings afetam a capacidade de um LLM (Large Language Model) de responder a perguntas com base em documentos externos. O código compara a performance de quatro modelos distintos na tarefa de recuperação de contexto para uma série de perguntas pré-definidas.


## 🚀 Tecnologias e Ferramentas

- **Python**: Linguagem principal.
- **Hugging Face**: Utilizado para carregar modelos de embeddings e o LLM **Flan-T5**.
- **PyMuPDF**: Biblioteca para extrair texto de arquivos PDF.
- **FAISS**: Ferramenta de busca de similaridade para encontrar os trechos de texto mais relevantes (`chunks`).
- **NLTK e RegEx**: Para processamento e limpeza de texto.
- **Gensim**: Utilizado para o modelo de embedding GloVe.
- **Pandas**: Para a organização e visualização dos resultados.

## 🧠 Fluxo do Projeto

1.  **Instalação de Dependências**: O notebook começa com a instalação das bibliotecas necessárias, incluindo `sentence-transformers`, `faiss-cpu`, `pymupdf`, entre outras.
2.  **Carregamento e Pré-processamento**: Vários arquivos PDF são carregados de um diretório e seu conteúdo textual é extraído. O texto é então limpo e dividido em "chunks" (pedaços menores de texto) para facilitar a busca.
3.  **Geração de Embeddings**: Quatro modelos de embeddings são utilizados para converter os chunks e as perguntas em vetores numéricos:
    -   **MiniLM**
    -   **SBERT**
    -   **GloVe**
    -   **BERT base**
4.  **Criação de Índices FAISS**: Para cada conjunto de embeddings gerado, um índice FAISS é criado para permitir uma busca de similaridade extremamente rápida.
5.  **Recuperação e Geração**: Para cada pergunta, o sistema executa o seguinte processo para cada um dos quatro modelos de embedding:
    -   A pergunta é codificada em um vetor.
    -   O FAISS é consultado para recuperar os 5 chunks mais relevantes do PDF.
    -   Um **prompt** é construído, contendo a pergunta original e o contexto recuperado dos chunks.
    -   O LLM **Flan-T5** gera uma resposta baseada no prompt.
6.  **Avaliação e Comparação**: Os resultados de cada modelo (chunks recuperados e resposta gerada) são salvos em arquivos JSON e, em seguida, compilados em uma tabela comparativa usando **Pandas**, permitindo uma análise visual do desempenho de cada modelo.

## 📋 Resultados Finais

O notebook `Etapa_7_RAG.ipynb` e o script `etapa_7_rag.py` são responsáveis por essa avaliação, e o resultado final é uma tabela que permite comparar qual modelo de embedding foi mais eficaz em recuperar o contexto correto para cada pergunta, impactando diretamente a qualidade da resposta do LLM.

**link codigo:** https://colab.research.google.com/drive/18cY61T7MYsoA42lS2a0l0EZwBBOjOmKW?usp=sharing%20/%20

**link analise codigo:** https://colab.research.google.com/drive/1PattfsfM1MirBVetOnyro6HW0S1Dm-am?usp=sharing

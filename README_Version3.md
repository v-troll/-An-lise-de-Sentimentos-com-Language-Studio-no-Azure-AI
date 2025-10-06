# Análise de Sentimentos com Language Studio no Azure AI

Este projeto demonstra como realizar **análise de sentimentos** utilizando o Language Studio do Azure AI. Ele serve como um guia prático para configurar e executar o serviço, além de analisar textos em português e outros idiomas.

## Funcionalidades

- Detecta o sentimento (positivo, negativo, neutro) de textos.
- Suporte para múltiplos idiomas.
- Integração fácil com o Language Studio no Azure AI.
- Resultados detalhados por frase e documento.

## Pré-requisitos

- Conta no [Microsoft Azure](https://azure.microsoft.com/).
- Recurso de Language Studio criado no portal Azure.
- Python 3.8+ (se utilizar exemplos em Python).
- [Azure AI SDK para Python](https://pypi.org/project/azure-ai-textanalytics/) instalado.

## Instalação

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repo.git
   ```
2. Instale as dependências:
   ```bash
   pip install azure-ai-textanalytics
   ```

## Como usar

1. **Configure as credenciais** do Azure (endpoint e chave de acesso).
2. **Execute o script de exemplo**:
   ```python
   from azure.ai.textanalytics import TextAnalyticsClient
   from azure.core.credentials import AzureKeyCredential

   endpoint = "SEU_ENDPOINT"
   key = "SUA_CHAVE"

   client = TextAnalyticsClient(endpoint=endpoint, credential=AzureKeyCredential(key))

   documents = ["O produto é excelente!", "O atendimento foi ruim."]
   response = client.analyze_sentiment(documents, language="pt")
   for doc in response:
       print(doc.sentiment, doc.confidence_scores)
   ```

3. **Veja os resultados** no terminal ou integre em sua aplicação.

## Minha Experiência

Ao utilizar o Language Studio no Azure AI para análise de sentimentos, tive uma experiência bastante positiva. A interface facilita o envio de textos e a visualização dos resultados, tornando o processo rápido e intuitivo. O serviço foi capaz de identificar nuances de sentimentos em textos em português com boa precisão, e a integração via API permitiu automatizar análises em escala.

Além disso, a documentação e exemplos oferecidos pela plataforma ajudaram bastante na implementação. Recomendo o uso para quem busca uma solução prática e escalável de análise de sentimentos!

## Licença

Este projeto está licenciado sob a MIT License.

## Contato

Dúvidas ou sugestões? Abra uma issue ou mande um e-mail para [paulopaiva98@gmail.com].
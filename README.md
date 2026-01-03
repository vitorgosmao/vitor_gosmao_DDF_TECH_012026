# Case técnico Dadosfera

Item 0: 
- Planejamento
    - Fluxograma do projeto

"`flowchart TD
    A[Início] --> B[Entendimento do Problema]
    B --> C[Escolha da Base de Dados]
    C --> D["Ingestão de Dados"]
    D --> F[Exploração dos Dados]
    F --> G[Preparação dos Dados]
    G --> H[Modelagem Analítica / ML]
    H --> I[Visualização e Insights]
    I --> J[Documentação e Entrega]
    J --> K[Fim]`"

Item 1: 
- Definição da base de dados seguindo o case proposto (e-commerce):
    - Transções Frandulentas

Item 2:
- Integração Dadosfera:
    - Dados armazenado na AWS (bucket s3)
    - Criada conexão e pipeline para ingestão dos dados

Item 3:
- Catalogação dos dados: 
    - Criar documento descrevendo a base inserida

Item 4: 
- Qualidade dos Dados:
    - Gerar relatório de qualidade de dados utilizando biblioteca apropriada
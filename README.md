# 🚀 Desafio DIO - AWS Step Functions

## 📖 Sobre o Desafio
Este repositório foi criado para documentar minha prática no laboratório da DIO sobre *workflows automatizados com AWS Step Functions*.  
O objetivo é consolidar os conceitos aprendidos, registrar anotações e compartilhar aprendizados em um formato organizado.

---

## 🎯 Objetivos de Aprendizagem
•⁠  ⁠Aplicar os conceitos aprendidos em um ambiente prático;
•⁠  ⁠Documentar processos técnicos de forma clara e estruturada;
•⁠  ⁠Utilizar o GitHub como ferramenta de compartilhamento de documentação técnica.

---

## 🛠️ Tecnologias e Ferramentas
•⁠  ⁠*AWS Step Functions*
•⁠  ⁠*AWS Lambda*
•⁠  ⁠*AWS Services* (S3, DynamoDB, SQS, SNS, Batch, etc.)
•⁠  ⁠*GitHub*
•⁠  ⁠*Markdown*

---

## 📂 Estrutura do Repositório
•⁠  ⁠\⁠ README.md\ ⁠ → Documentação principal  
•⁠  ⁠\⁠ /images\ ⁠ → Capturas de tela do laboratório  
•⁠  ⁠\⁠ /src\ ⁠ → Arquivos de exemplo (JSON/YAML dos workflows ou funções auxiliares)  

---

## 🌐 O que é o AWS Step Functions?
O *AWS Step Functions* é um serviço que permite a criação de *fluxos de trabalho visuais e automatizados* para aplicações distribuídas.  
Ele ajuda a *orquestrar microsserviços, pipelines de dados e tarefas assíncronas*, reduzindo a necessidade de código manual para integrações complexas.  
👉 [Saiba mais aqui](https://aws.amazon.com/pt/step-functions/)

---

## 💡 Benefícios Principais
•⁠  ⁠*Integração rápida:* crie fluxos de trabalho em minutos com o *Workflow Studio* (drag and drop).  
•⁠  ⁠*Automação simples:* automatize workflows com mais de *220 serviços da AWS* sem esforço adicional de código.  
•⁠  ⁠*Processamento sob demanda:* suporte a workloads em paralelo e de grande escala.  
•⁠  ⁠*Visualização clara:* acompanhe execuções e falhas em tempo real com diagramas intuitivos.

---

## ⚙️ Como Funciona
•⁠  ⁠Modelagem de workflows como uma *máquina de estados*.  
•⁠  ⁠Suporte a *paralelismo, espera, escolhas condicionais e tratamento de erros*.  
•⁠  ⁠Integração com serviços como Lambda, DynamoDB, SNS, SQS, S3 e muitos outros.  
•⁠  ⁠*Monitoramento detalhado* de cada etapa de execução.  

---

## 📌 Casos de Uso
•⁠  ⁠*Automação de segurança e TI:* respostas a incidentes, reconciliação de logs, aprovações manuais.  
•⁠  ⁠*Workloads em paralelo:* processamento massivo de dados, imagens, logs ou transações.  
•⁠  ⁠*ETL (Extração, Transformação e Carga):* execução ordenada e confiável de pipelines de dados.  
•⁠  ⁠*Orquestração de microsserviços:* encadear funções Lambda e serviços AWS em aplicações serverless.  

---

## 💰 Preço e Nível Gratuito
•⁠  ⁠O *nível gratuito* inclui *4.000 transições de estado por mês*.  
•⁠  ⁠Após isso, cobra-se conforme a quantidade de transições realizadas.  
•⁠  ⁠Consulte sempre a [página de preços da AWS](https://aws.amazon.com/pt/step-functions/pricing/) para detalhes atualizados.  

---

## 📜 Exemplos

### Exemplo de definição Step Function (JSON)
\⁠ \ ⁠`json
{
  "Comment": "Exemplo de Step Function simples",
  "StartAt": "HelloWorld",
  "States": {
    "HelloWorld": {
      "Type": "Pass",
      "Result": "Olá, Step Functions!",
      "End": true
    }
  }
}
\⁠ \ ⁠`

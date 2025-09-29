# Projeto de Testes de Performance com JMeter

Este projeto foi desenvolvido como parte do curso **Qualidade de Software**, com foco em testes de performance utilizando o Apache JMeter.

## Objetivo

Demonstrar a aplicação prática de conceitos de testes de performance, incluindo configuração e execução de testes com JMeter.

## Tópicos Abordados

### 📊 Configuração de Massa de Dados
- Utilização de CSV Data Set Config para parametrização de testes com dados variáveis
- Configuração de arquivos CSV para simulação de diferentes cenários de usuário

### 🔧 Plugins e Monitoria
- Implementação de plugins para coleta de métricas e monitoria em tempo real durante a execução dos testes
- Configuração de listeners customizados para análise detalhada de performance

### 📹 Gravação de Fluxo
- Utilização do HTTP(S) Test Script Recorder para captura e reprodução de fluxos de usuário
- Configuração do HTTP Cookie Manager para manutenção de sessão

### 📈 Análise de Resultados
- Interpretação de relatórios e métricas de performance gerados pelo JMeter
- Identificação de gargalos e pontos de otimização

## Estrutura do Projeto

```
jmeter/
├── performance/
│   └── Jmeter-Teste.jmx          # Arquivo principal de teste de performance
├── gravacao/
│   └── HTTP Cookie Manager.jmx    # Configuração para gravação de fluxo com cookies
├── imagens/
│   ├── 1.PNG                     # Screenshots das configurações
│   ├── 2.PNG                     # CSV Data Set Config
│   ├── 3.PNG                     # HTTP Cookie Manager
│   ├── 4.PNG                     # Gravação de Fluxo
│   ├── 5.PNG                     # Plugins e Monitoria
│   └── ... (6.PNG - 10.PNG)      # Demais imagens do projeto
├── video/
│   └── Jmeter.mp4                # Demonstração em vídeo da execução
└── README.md                     # Documentação do projeto
```

## Tecnologias Utilizadas

- **Apache JMeter** - Ferramenta principal para execução dos testes
- **Plugins JMeter** - Customizados conforme necessidade do projeto
- **CSV** - Para configuração de massa de dados variável
- **HTTP(S) Test Script Recorder** - Para captura de fluxos de usuário

## Funcionalidades Implementadas

✅ Configuração de planos de teste estruturados
✅ Gerenciamento de cookies HTTP para manutenção de sessão
✅ Parametrização de dados através de arquivos CSV
✅ Implementação de listeners customizados para análise
✅ Configuração de thread groups para simulação de carga
✅ Validação de respostas e assertivas de performance

## Resultados e Aprendizado

Este projeto demonstra competência em:
- Planejamento de cenários de teste de performance
- Configuração de ambiente de testes
- Execução de testes com diferentes cargas de trabalho
- Análise detalhada de resultados para identificação de gargalos
- Recomendações de otimização baseadas em métricas coletadas

## Observação

Este projeto reflete o conhecimento adquirido durante o curso, com foco na aplicação prática do JMeter para testes de performance, incluindo preparação de ambiente, configuração de massa de dados e análise de resultados.

---

**Autor:** Wenderson Silva
**Categoria:** Automação QA - Performance Testing
**Status:** Concluído
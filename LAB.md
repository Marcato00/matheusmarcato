# Caderno de ideias

[← Voltar ao perfil](README.md)

Este espaço é meu laboratório de perguntas e hipóteses. As ideias abaixo são **propostas de estudo**, não produtos lançados nem resultados comprovados. A intenção é construir protótipos pequenos, medir o que acontece e documentar o aprendizado.

## 1. Integrações confiáveis

**Pergunta:** como comunicar dois sistemas sem duplicar registros ou perder eventos quando um deles estiver indisponível?

- Explorar APIs REST, validação, idempotência, filas e reprocessamento.
- Criar um ambiente de testes com falhas simuladas.
- Avaliar registros duplicados, recuperação de falhas e rastreabilidade.

## 2. Automação com inteligência artificial

**Pergunta:** em quais etapas a IA ajuda a equipe sem substituir decisões que exigem julgamento humano?

- Testar classificação de mensagens e organização de informações com dados fictícios.
- Adicionar aprovação humana, tratamento de baixa confiança e logs.
- Avaliar qualidade das respostas, retrabalho e segurança.

## 3. Dados que orientam decisões

**Pergunta:** como transformar dados operacionais em indicadores úteis, consistentes e explicáveis?

- Construir um pipeline de dados sintéticos com validação e agregação.
- Criar indicadores com definição, origem e período explícitos.
- Testar a consistência de resultados e a facilidade de interpretação.

## 4. Backend pronto para evoluir

**Pergunta:** qual é a arquitetura mais simples que atende os requisitos atuais e permite crescer depois?

- Desenvolver uma API em Python, com autenticação, banco relacional e documentação de endpoints.
- Configurar testes, Docker, observabilidade básica e um processo de deploy reproduzível.
- Avaliar cobertura de comportamentos críticos, tempo de recuperação e manutenção.

## Critério para transformar uma ideia em projeto

1. Identificar o problema e quem é afetado.
2. Definir uma hipótese e o menor protótipo útil.
3. Construir com dados de teste e requisitos claros.
4. Medir, registrar limitações e decidir o próximo passo.

> Não é sobre usar todas as tecnologias. É sobre escolher as que resolvem o problema da melhor forma.

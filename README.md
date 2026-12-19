# GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Documentação técnica e estudo conceitual desenvolvido para o desafio de projeto da **DIO** (*GuardAI: Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades*).

> **Aviso de Ética e Segurança:** Todo o conteúdo deste repositório tem finalidade exclusivamente educacional e defensiva. A análise de falhas como SQL Injection é abordada sob a ótica de revisão de código, prevenção e remediação segura, sem exploração ofensiva em ambientes de produção.

---

## 1. Visão Geral do Projeto

O **GuardAI** representa a especialização de um agente de IA (no contexto do desafio, o DIO Agent / Hermes) para atuar como mentor de **AppSec (Application Security)**, orientando revisões de código, identificação de riscos e adoção de boas práticas sem necessidade de retreinar modelos do zero.

---

## 2. Especialização e Extensões em Markdown

A personalização do agente segue uma abordagem modular baseada em documentação estruturada:

* **Persona e tom técnico:** postura didática, objetiva e orientada a evidências de segurança.
* **Base de fundamentos:** conceitos de autenticação, validação de entrada, gestão de segredos e defesa em profundidade.
* **Skills / extensões:** regras de revisão de código para apontar pontos críticos, explicar o impacto real e propor correções testáveis.

---

## 3. Estudo de Caso Conceitual: SQL Injection

### 3.1. Cenário vulnerável (conceito)
* Ocorre quando entradas fornecidas pelo utilizador são concatenadas diretamente numa string de consulta à base de dados.
* Permite que caracteres especiais alterem a estrutura lógica do comando SQL.

### 3.2. Correção recomendada: consultas parametrizadas
* **Separação entre código e dados:** os parâmetros são enviados à parte do comando SQL, impedindo que inputs sejam interpretados como instruções.
* **Camadas adicionais:** validação estrita de tipos/formatos, princípio do menor privilégio no utilizador da base de dados, tratamento genérico de erros e testes automatizados (SAST/DAST).

---

## 4. Evidências e Organização do Repositório

* `README.md`: arquitetura conceitual, especialização do agente e plano de remediação.
* *(Opcional)* Capturas ou registos sanitizados de sessões de análise (sem credenciais, tokens ou dados sensíveis).

---

## 5. Conclusão

Combinar agentes especializados orientados por Markdown com fundamentos sólidos de AppSec acelera a triagem de vulnerabilidades e reforça a cultura de código seguro — especialmente quando acompanhado de consultas parametrizadas e revisão humana.
# miniguia-estudos-ciberseguranca
Miniguia de estudos para iniciantes em Cibersegurança criado com o Google NotebookLM para o desafio prático da DIO. Contém cronograma estruturado, glossário técnico e prompts reutilizáveis baseados em fontes oficiais como NIST, CISA, OWASP e CERT.br.


# 🛡️ Miniguia de Estudos em Cibersegurança para Iniciantes

## 📝 Contexto e Objetivos
Este projeto foi desenvolvido como parte do desafio prático da plataforma **DIO (Digital Innovation One)**: *“Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM”*. 

O objetivo principal é construir um **Repositório Nota 10** que funcione como um guia de estudos estruturado para entusiastas e estudantes que desejam ingressar na área de Cibersegurança, partindo do nível absolutamente iniciante. Utilizando o **NotebookLM da Google**, sintetizamos materiais de alta credibilidade técnica para criar uma trilha de aprendizagem lógica, acessível e otimizada.

---

## 📚 Curadoria de Fontes
Para alimentar o cérebro do NotebookLM, foram selecionadas fontes públicas, oficiais e de renome internacional e nacional:

1. **CISA (Cybersecurity and Infrastructure Security Agency):** [Cybersecurity Basics & Cyber Essentials](https://ftc.gov) - Fundamentos de proteção digital e higiene cibernética.
2. **NIST (National Institute of Standards and Technology):** [Cybersecurity Framework Quick Start Guide](https://nist.gov) - Governança e os 5 pilares globais de gestão de riscos (Identificar, Proteger, Detectar, Responder e Recuperar).
3. **OWASP (Open Worldwide Application Security Project):** [OWASP Top 10](https://owasp.org) - Mapeamento das principais vulnerabilidades e riscos em aplicações web.
4. **CERT.br (Comitê Gestor da Internet no Brasil):** [Cartilha de Segurança para Internet](https://cert.br) - Contextualização do cenário brasileiro, engenharia social e segurança cotidiana.
5. **Harvard University (Conteúdo em Vídeo):** [Harvard CS50's Intro to Cybersecurity](https://youtube.com) - Fundamentos acadêmicos sobre segurança, criptografia e privacidade.
6. **Perícia Hacker & Descomplica Redes (Conteúdo em Vídeo):** Trilhas práticas em português cobrindo o mercado de trabalho, redes e laboratórios iniciais.

---

## 🧠 Engenharia de Prompts e "Cicatrizes"
Para extrair o melhor resultado do NotebookLM, o processo passou por iterações e refinamentos de prompts. Abaixo estão documentados os testes ("cicatrizes") e as soluções refinadas:

*   **Prompt Inicial (Falha/Genérico):** *"Resuma o que é cibersegurança com base nos documentos carregados."*
    *   *Resultado:* A IA trouxe uma resposta enciclopédica, longa e sem fins didáticos para um aluno iniciante.
*   **Prompt Refinado (Sucesso - Incorporado ao Projeto):** *"Aja como um professor especialista em segurança da informação. Com base estritamente nas fontes fornecidas (NIST e CERT.br), crie uma trilha de estudos dividida em 4 semanas. Cada semana deve focar em 1 pilar e conter um exemplo prático do dia a dia."*
    *   *Resultado:* Cronograma extremamente didático e pronto para consumo.

---

## 🎯 Miniguia de Estudo (Entrega Final)

### 📖 Resumo Estruturado do Assunto
A cibersegurança fundamenta-se na proteção de sistemas, redes e dados contra ataques digitais. O aprendizado moderno deve seguir o framework do **NIST**, dividindo as ações em identificar ativos críticos e protegê-los contra ameaças. 

A nível de código e web, o **OWASP Top 10** dita as regras de blindagem, enquanto o **CERT.br** foca no elo mais fraco da corrente: o fator humano (evitando ataques de Engenharia Social como *Phishing*).

### 🗂️ Glossário de Conceitos Aprendidos
*   **Phishing:** Técnica de engenharia social usada para enganar usuários e obter informações confidenciais por meio de mensagens falsas.
*   **Malware:** Software malicioso (vírus, ransomware, trojans) projetado para causar danos ou invasões a um sistema.
*   **Framework NIST:** Conjunto de diretrizes globais para mitigar riscos de cibersegurança em organizações.
*   **Vulnerabilidade:** Uma fraqueza ou brecha em um sistema de computação que pode ser explorada por um atacante.
*   **Criptografia:** Processo de codificação de informações para que apenas pessoas autorizadas consigam lê-las.

### 🗺️ Cronograma de Estudos Recomendado (Gerado pelo NotebookLM)
*   **Semana 1: Fundamentos e Higiene Cibernética** (Fonte: CISA / CERT.br) -> Conceitos de senhas, autenticação em duas etapas e segurança em redes Wi-Fi.
*   **Semana 2: Arquitetura de Defesa** (Fonte: NIST) -> Entendimento profundo dos conceitos de identificação de riscos e proteção de dados.
*   **Semana 3: Segurança Web** (Fonte: OWASP) -> Estudo das falhas mais comuns de aplicações e como desenvolvedores se defendem.
*   **Semana 4: Computação e Prática** (Fonte: Harvard CS50) -> Compreensão de como os sistemas operacionais e códigos lidam com privacidade.

---

## 🚀 Prompts Reutilizáveis para o NotebookLM
Copie e cole estes prompts no seu chat do NotebookLM para continuar estudando com este caderno:

```text
1. "Crie um simulado de 5 perguntas de múltipla escolha com base na seção do OWASP Top 10 para testar meus conhecimentos."
2. "Explique o conceito de criptografia simétrica e assimétrica usando uma analogia simples de caixas de correio."
3. "Com base no vídeo da Harvard, quais são os maiores erros que programadores iniciantes cometem em relação à segurança?"
```

---
💡 *Este repositório foi criado para fins educacionais e serve como portfólio prático de uso de Inteligência Artificial integrada à curadoria de dados.*

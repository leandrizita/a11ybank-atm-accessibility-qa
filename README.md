# a11ybank-atm-accessibility-qa
Projeto de QA voltado à validação de acessibilidade, usabilidade, segurança e automação de testes em terminais de autoatendimento bancário (ATM), com foco no pagamento de boletos por pessoas com deficiência (PCD).

# ♿ A11yBank — QA de Acessibilidade em Terminais Bancários

### Quality Assurance | Testes de Acessibilidade | Automação | Banking | Inclusão Digital

---

## 📌 Sobre o Projeto

O **A11yBank** é um projeto de Quality Assurance (QA)
voltado à validação de acessibilidade, usabilidade,
segurança e confiabilidade em terminais de autoatendimento
bancário (ATM).

O projeto tem como principal objetivo avaliar a jornada
de pagamento de boletos bancários, considerando as
necessidades de pessoas com deficiência (PCD).

A proposta é simular um ambiente bancário no qual
diferentes usuários possam realizar operações financeiras
com autonomia, segurança e acessibilidade.

São contemplados diferentes perfis de deficiência:

- Deficiência visual;
- Deficiência auditiva;
- Deficiência motora;
- Deficiência intelectual e cognitiva;
- Deficiências múltiplas.

O projeto utiliza estratégias de testes manuais e
automatizados para identificar barreiras de acessibilidade
e validar a experiência do usuário durante a operação.

---

## 🎯 Objetivos do Projeto

- Validar a acessibilidade da jornada de pagamento
  de boletos em terminais bancários.
- Identificar barreiras que dificultem a utilização
  do terminal por pessoas com deficiência.
- Automatizar testes de acessibilidade.
- Validar navegação por teclado e leitores de tela.
- Avaliar contraste, legibilidade e apresentação
  das informações.
- Validar mensagens de erro e confirmação.
- Garantir a integridade das transações financeiras.
- Prevenir pagamentos duplicados.
- Promover uma experiência bancária mais inclusiva.

---

## 🏧 Escopo Funcional

A jornada de pagamento contemplada no projeto inclui:

1. Iniciar atendimento no terminal.
2. Selecionar a opção de pagamentos.
3. Selecionar pagamento de boleto.
4. Informar ou realizar a leitura do código de barras.
5. Consultar os dados do beneficiário.
6. Visualizar o valor e os dados da operação.
7. Confirmar o pagamento.
8. Realizar a autenticação da transação.
9. Processar o pagamento.
10. Apresentar a confirmação da operação.
11. Disponibilizar o comprovante.
12. Finalizar a sessão.

---

## ♿ Escopo de Acessibilidade

### Deficiência Visual

- Orientação por áudio.
- Compatibilidade com leitores de tela.
- Identificação tátil dos controles.
- Suporte a Braille nos componentes físicos.
- Ampliação de caracteres.
- Contraste adequado.
- Informações não dependentes exclusivamente de cores.

### Deficiência Auditiva

- Instruções apresentadas visualmente.
- Alertas visuais de erros e confirmações.
- Informações textuais equivalentes às mensagens sonoras.
- Comunicação clara durante o processamento.

### Deficiência Motora

- Controles acessíveis.
- Áreas de interação adequadas.
- Tempo suficiente para realização das operações.
- Avisos antes do encerramento da sessão.
- Alternativas para interações que exigem precisão motora.

### Deficiência Intelectual e Cognitiva

- Linguagem simples e objetiva.
- Instruções sequenciais.
- Redução de informações simultâneas.
- Confirmação clara dos dados financeiros.
- Prevenção de erros.
- Possibilidade de correção antes da confirmação.

---

## 🧪 Estratégia de Testes

O projeto contempla diferentes níveis e abordagens
de testes de software.

| Tipo de Teste | Objetivo |
|---|---|
| Funcional | Validar as funcionalidades de pagamento |
| Acessibilidade | Identificar barreiras de utilização |
| Usabilidade | Avaliar a experiência do usuário |
| E2E | Validar a jornada completa |
| Regressão | Identificar impactos de alterações |
| API | Validar serviços de pagamento |
| Integração | Validar comunicação entre componentes |
| Segurança | Proteger dados e transações |
| Exploratório | Identificar comportamentos inesperados |
| Manual | Validar aspectos não cobertos pela automação |

---

## 🛠️ Tecnologias e Ferramentas

| Tecnologia | Aplicação |
|---|---|
| Playwright | Automação de testes E2E |
| TypeScript | Desenvolvimento dos testes |
| axe-core | Auditoria automatizada de acessibilidade |
| Cucumber | Especificação de cenários BDD |
| Gherkin | Escrita de cenários de testes |
| Postman | Testes de API |
| Newman | Execução automatizada de coleções |
| GitHub Actions | Integração contínua |
| Lighthouse | Auditoria complementar |
| NVDA | Validação com leitor de tela |
| VoiceOver | Validação com tecnologia assistiva |
| Git / GitHub | Versionamento e gestão do projeto |

---

## 📋 Cenários de Testes

### Acessibilidade

- [ ] Navegação utilizando teclado.
- [ ] Identificação e gerenciamento do foco.
- [ ] Leitura de instruções por áudio.
- [ ] Compatibilidade com leitores de tela.
- [ ] Verificação de contraste.
- [ ] Ampliação de fontes.
- [ ] Identificação de controles.
- [ ] Mensagens de erro acessíveis.
- [ ] Confirmação acessível de pagamento.
- [ ] Aviso de encerramento de sessão.

### Pagamento de Boletos

- [ ] Pagamento com código de barras válido.
- [ ] Rejeição de código de barras inválido.
- [ ] Validação de boleto vencido.
- [ ] Confirmação dos dados do beneficiário.
- [ ] Validação do valor da operação.
- [ ] Tratamento de falha de comunicação.
- [ ] Tratamento de timeout.
- [ ] Prevenção de pagamento duplicado.
- [ ] Consulta do status da transação.
- [ ] Emissão de comprovante.

### Segurança e Integridade

- [ ] Proteção dos dados financeiros.
- [ ] Controle de sessão.
- [ ] Prevenção de transações duplicadas.
- [ ] Tratamento de falhas de processamento.
- [ ] Proteção de informações em logs.
- [ ] Validação da confirmação da operação.

---

## 📚 Referências e Normas

O projeto utiliza como referências:

- WCAG 2.2 — Diretrizes de Acessibilidade para
  Conteúdo Web.
- Lei Brasileira de Inclusão — Lei nº 13.146/2015.
- ABNT NBR 17060 — Acessibilidade em aplicativos
  de dispositivos móveis, como referência complementar.
- eMAG — Modelo de Acessibilidade em Governo Eletrônico,
  como referência complementar.

A aplicação das referências deverá considerar
a natureza física e digital dos terminais bancários.

---

## 📊 Indicadores de Qualidade

Os seguintes indicadores serão utilizados para
acompanhar os resultados dos testes:

| Indicador | Descrição |
|---|---|
| Taxa de aprovação de acessibilidade | Percentual de testes aprovados |
| Violações críticas | Quantidade de barreiras críticas |
| Cobertura WCAG | Critérios aplicáveis avaliados |
| Taxa de aprovação E2E | Percentual de fluxos aprovados |
| Defeitos identificados | Total de defeitos encontrados |
| Integridade de pagamento | Validação das transações |
| Conclusão de tarefas | Sucesso das tarefas nos testes com usuários |

---

## ⚙️ Execução do Projeto

### Pré-requisitos

- Node.js
- npm
- Git
- Visual Studio Code
- Navegador Chromium

### Instalação

```bash
git clone https://github.com/SEU-USUARIO/a11ybank-testes-acessibilidade-atm.git

cd a11ybank-testes-acessibilidade-atm

npm install

npx playwright install chromium
```

### Executar os testes

Executar todos os testes:

```bash
npx playwright test
```

Executar testes de acessibilidade:

```bash
npx playwright test tests/acessibilidade/
```

Executar testes E2E:

```bash
npx playwright test tests/e2e/
```

Visualizar relatório:

```bash
npx playwright show-report
```

---

## 🔄 Integração Contínua (CI/CD)

O projeto utiliza GitHub Actions para automatizar
a execução dos testes durante o processo de
desenvolvimento.

O pipeline contempla:

- Instalação das dependências.
- Preparação do ambiente de testes.
- Execução dos testes de acessibilidade.
- Execução dos testes funcionais.
- Geração de relatórios.
- Armazenamento das evidências de execução.

---

## ⚠️ Limitações e Considerações

Este projeto utiliza um ambiente simulado de
terminal bancário.

Os testes automatizados de interface não substituem
a validação dos componentes físicos do equipamento.

A avaliação completa de acessibilidade também exige:

- Testes manuais.
- Testes com tecnologias assistivas.
- Inspeção dos componentes físicos.
- Avaliação de usabilidade.
- Participação de pessoas com deficiência.

A aprovação em testes automatizados não representa,
isoladamente, certificação de conformidade com WCAG.

Todas as operações financeiras e informações
utilizadas no ambiente são fictícias.

---

## 🚀 Status do Projeto

Em desenvolvimento.

O projeto será evoluído por etapas, contemplando
a construção do simulador, automação dos cenários,
validação de acessibilidade e integração contínua.

---

## 👩‍💻 Autoria

Projeto desenvolvido para estudos e demonstração
de competências em:

- Quality Assurance;
- Engenharia de Testes;
- Automação de Testes;
- Testes de Acessibilidade;
- Sistemas Financeiros;
- Inclusão Digital.

---

## 📄 Licença

Este projeto está disponibilizado sob a licença MIT.

Consulte o arquivo LICENSE para mais informações.

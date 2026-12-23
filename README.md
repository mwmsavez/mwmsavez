# mwm

Automação, integrações e IA aplicada a rotinas contábeis e fiscais.

Construo sistemas que leem os documentos que a equipe já produz (PDF, Excel, CSV, TXT, XML), conectam
sistemas que não conversam entre si e conferem cada etapa. O trabalho repetitivo sai das mãos das pessoas
sem que se perca o controle do que foi feito.

Desenvolvimento assistido por IA (Claude Code, Codex e ChatGPT), com especificação, revisão e validação próprias.

Portfólio: **[savez-portfolio.vercel.app](https://savez-portfolio.vercel.app)**

---

## Em destaque: Painel de Obrigações Acessórias

Painel web que monta a lista mensal das obrigações fiscais e trabalhistas das empresas atendidas por um
escritório de contabilidade, calcula os vencimentos e dá baixa lendo os documentos que a equipe já salva.

**Situação:** em produção desde agosto de 2026, homologado pela gestão do escritório e usado pela equipe
desde outubro de 2026.

| Medida | Valor | Data |
|---|---|---|
| Empresas e filiais acompanhadas | mais de 500 | 16/12/2026 |
| Obrigações com vencimento em 11/2026 que já tinham baixa por documento | 2.947 de 2.948 | 22/12/2026 |
| Obrigações de 10/2026 comparadas que estavam conformes ou com diferença explicada | 93,8% | 16/12/2026 |
| Testes automatizados | mais de 4.500 | 22/12/2026 |

A baixa quer dizer que o documento foi registrado; não mede se a entrega saiu antes do prazo nem se o cliente
pagou. As obrigações dispensadas ficam fora da conta. O tempo economizado não foi medido.

Como funciona, decisões de projeto e limites:
**[painel-obrigacoes-acessorias](https://github.com/mwmsavez/painel-obrigacoes-acessorias)**

`TypeScript` `Next.js` `React` `Prisma` `PostgreSQL` `Node.js` `SQLite` `pdf.js` `Playwright` `Python` `PowerShell` `Vercel`

---

## Central de automação: obrigações fiscais, trabalhistas e contábeis

Aplicativo Windows que executa em lote as rotinas de um escritório de contabilidade: **24 automações em 17
portais e sistemas**. Estão nela a transmissão da DCTFWeb (mensal, com MIT e do 13º salário), as guias de
parcelamento da Receita Federal e da PGFN, consultas (Simples Nacional, inscrição estadual, situação fiscal,
pagamentos e Domicílio Eletrônico Trabalhista), DMS e livro fiscal da prefeitura, SPED, extratos de NF-e e
CT-e, apurações sem movimento, lançamento de notas de uso e consumo, balancetes, relatórios do Reinf, do
eSocial e da folha, fichas de registro, rescisões, extrato do FGTS e registro de certificados e procurações.

As rotinas rodam por agenda ou com um clique, uma por vez, a maioria a partir das planilhas de controle dos
setores. A maioria dos robôs é conferida por SHA-256 antes de rodar, a repetição quase sempre pula o que já
está pronto, e o resultado de cada empresa fica registrado, com aviso por e-mail. O login do gov.br é feito por
uma pessoa. Em produção desde setembro de 2026.

| Medida | Valor | Data |
|---|---|---|
| Processos registrados | 19.933 | 21/12/2026 |
| Documentos registrados | 31.232 | 21/12/2026 |
| Conferência dos certificados digitais na Caixa, quando nada mudou | de 198 min (primeiro lote) para 25 s | 24/09 e 31/10/2026 |
| Leitura diária da lista de pagamentos de um portal | de cerca de 60 para 7 a 16 páginas | 22/10 a 22/12/2026 |
| Linhas de código | 138.852, das quais 39.005 de testes | 16/12/2026 |

Os totais contam também o que foi registrado, desde agosto de 2026, pelas ferramentas que deram origem à central.

Como funciona, decisões de projeto e limites:
**[central-de-automacao](https://github.com/mwmsavez/central-de-automacao)**

`C# (.NET)` `Python` `Node.js` `Playwright` `PowerShell` `.NET 10 (FlaUI)` `UI Automation` `APIs Google` `OCR`

---

## Outros projetos

Todos em uso na rotina de um escritório contábil. O código é privado porque os sistemas trabalham com dados de
clientes. Os que têm link abrem um repositório de apresentação, sem código.

| Projeto | O que resolve | Stack |
|---|---|---|
| **[Emissor de NFS-e pelo padrão nacional](https://github.com/mwmsavez/emissor-nfse-nacional)** | Aplicativo Windows que emite, consulta e cancela nota de serviço direto na API do Emissor Nacional, com o certificado A1 da empresa. Busca o cliente pelo CNPJ, confere e corrige o CEP, valida o XML no esquema oficial e consulta a API antes de reenviar, para não duplicar a nota. Para o Simples Nacional, em versões sem retenção e com ISS retido pelo tomador, com os códigos do IBS e da CBS nas notas a partir de janeiro de 2027 (em dezembro, cinco notas com esses códigos foram autorizadas no ambiente de testes do governo; faltam dois campos previstos para 24/12/2026). 488 testes automatizados (23/12/2026). Código e testes escritos com IA, sob minha direção | C# · .NET 8 · WPF · Inno Setup |
| **[Fiscal HUB](https://github.com/mwmsavez/fiscal-hub-vitrine)** | Reúne quatro ferramentas do setor fiscal em um aplicativo de Windows: auditoria do SPED Fiscal com os XML de NF-e e CT-e, ajuste do DIFAL (E111/E113), crédito presumido e crédito de ICMS do Simples Nacional. Na auditoria, a pessoa informa só o SPED, e o programa busca os XML. O histórico é compartilhado, e as 39 comparações com os programas originais, com arquivos reais, deram resultado igual. Em produção desde 12/2026. A ideia foi do coordenador do setor. Desenvolvi com assistência de IA; a especificação, os testes em produção e a validação são meus | C# · Windows Forms · Python · SQLite · PowerShell |
| **[Reajuste de Dissídio](https://github.com/mwmsavez/reajuste-dissidio)** | Calcula o dissídio de cada funcionário pelas regras de 11 convenções coletivas (proporcionalidade, piso, teto, horistas e desconto de aumentos lidos do PDF de alterações salariais), com conferência antes de gerar a planilha do cliente, que também alimenta o cálculo do retroativo. Em produção desde 07/2026: cerca de 1.280 funcionários de 63 empresas até 30/11/2026, com 62 testes automatizados. Desenvolvimento assistido por IA (Claude Code), com especificação, revisão e validação próprias | Python · tkinter · openpyxl · pdfplumber |
| **Retroativo do dissídio** | Calcula o retroativo a partir da planilha do reajuste e gera o arquivo de importação da folha no Alterdata | Python |
| **[Gerador Alterdata (importação do ponto)](https://github.com/mwmsavez/gerador-alterdata)** | Transforma as planilhas de lançamentos, os espelhos de ponto e os resumos de lançamentos em PDF dos clientes no TXT de importação do Alterdata, confere código e nome de cada funcionário, memoriza os códigos confirmados e bloqueia valores inválidos. Em uso pelo Departamento Pessoal desde 09/2026. Projeto independente, sem vínculo com a Alterdata | Python · tkinter · SQLite · PyMuPDF |
| **Faturamento consolidado** | Calcula o faturamento de até 12 competências a partir das apurações de vários sistemas (Alterdata, Sistema JB, PROMOB e outros), consolida matriz e filiais, confere com o balancete e a DRE e gera o demonstrativo em PDF, pronto para a assinatura do responsável legal, arquivando os documentos usados e enviando o demonstrativo e a memória de cálculo por e-mail à contabilidade | Python |
| **Gestão de Extratos Bancários** | Lê a caixa de e-mail central, reconhece os extratos pelo conteúdo, identifica banco, conta, titular e competência, confronta a empresa com o cadastro do mês e arquiva o PDF na rede com nome padronizado, conferindo a cópia por hash e recibo assinado antes de retirar o original do Drive. Separa o documento guardado do pedido do cliente, que fica pendente até alguém responder. Em operação desde 09/2026 | Google Apps Script · Node.js · PowerShell · APIs Google · OCR |
| **Apurações sem movimento** | Cruza a relação de empresas com os documentos de conferência antes de gerar as apurações de ICMS, ISSQN e PIS/COFINS sem movimento. Empresa com pendência é bloqueada com o motivo; arquivo existente nunca é sobrescrito. Desde 10/2026, também roda integrado à central de automação | Python |
| **SPED Fiscal** | Cálculo do DIFAL e dos ajustes E111/E113. Desde 12/2026, também faz parte do Fiscal HUB | Python |
| **Ressarcimento de IPI** | Gera os arquivos R11 e R12 para importação no PER/DCOMP Web | Python |
| **Folha → contabilidade** | Integra os relatórios de folha do Alterdata ao arquivo de importação contábil do Infor | Python |

---

## Como eu trabalho

- **Começo pelo processo real**, não pelo desenho: volume, exceções e onde a rotina trava.
- **Regra determinística onde uma regra resolve; IA só onde gera valor verificável**, com conferência
  humana na decisão final.
- **Meço contra os arquivos de produção** antes de dizer que funciona: reconhecer o documento não prova
  que os valores foram lidos.
- **Repetível e rastreável**: rodar de novo quase sempre pula o que já está pronto, e as decisões importantes
  registram quem, quando e por quê.

---

## Tecnologias

**Linguagens** · TypeScript · JavaScript · Python · C# · SQL · PowerShell<br>
**Web** · Next.js · React · Tailwind CSS · APIs REST<br>
**Dados** · PostgreSQL · Prisma · SQLite · Excel<br>
**Automação e documentos** · Node.js · Playwright · pdf.js · Google Apps Script · OCR · XML<br>
**Entrega** · Git · GitHub · Vercel · Agendador de Tarefas do Windows

---

Contato: **[savez-portfolio.vercel.app/contato](https://savez-portfolio.vercel.app/contato)** · [LinkedIn](https://www.linkedin.com/in/max-william-minetto-79b404424/)

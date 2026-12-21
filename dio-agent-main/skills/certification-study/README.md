# Skill: Estudo para Certificações e Faculdade (`certification-study`)

Esta skill foi feita para especializar o DIO Agent em ajudar estudantes que estão se preparando para uma disciplina da universidade ou para uma certificação (como o **CompTIA Security+**), tanto nos estudos atuais quanto em jornadas futuras.

## Por que essa especialização foi criada
O objetivo foi transformar o agente em um parceiro de estudos metódico — que não apenas despeja teoria ou incentiva "decoreba", mas guia o estudante por domínios ou capítulos, prioriza estudo ativo e garante compreensão antes de avançar.

## Como funciona
Seguindo o roteiro definido em [`SKILL.md`](SKILL.md) e os princípios de [`agent/knowledge/study-methods.md`](../../agent/knowledge/study-methods.md):
1. **Entende o objetivo e o nível:** pergunta antes de explicar qual é a certificação ou matéria, a data da prova, o nível atual e o que já domina.
2. **Diagnostica lacunas e divide o conteúdo:** segmenta o estudo em capítulos ou domínios da prova para focar onde há mais dificuldade.
3. **Aplica estudo ativo:** conduz com explicações curtas, *active recall* (responder sem consultar), blocos de estudo, perguntas de fixação e simulados passo a passo sem entregar a resposta pronta.
4. **Organiza revisões:** estrutura revisões futuras (como revisão espaçada e resumo dos pontos errados) usando somente fontes confiáveis.

## Melhoria escolhida
- **Formato de saída padronizado:** todas as respostas da skill concluem sempre com **1 pergunta de checagem** e **1 próximo passo**, a menos que o estudante tenha chegado ao fim da tarefa.

## Arquivos criados e alterados neste laboratório
- **Criado:** [`skills/certification-study/SKILL.md`](SKILL.md) — instruções, etapas, formato de saída e limites da skill.
- **Criado:** [`skills/certification-study/README.md`](README.md) — documentação da skill.
- **Criado:** [`agent/knowledge/study-methods.md`](../../agent/knowledge/study-methods.md) — base de conhecimento sobre estudo ativo, preparação por domínios e hábitos a evitar.
- **Alterado:** [`agent/persona.md`](../../agent/persona.md) — postura de parceiro de estudos metódico, sem incentivar "decoreba" e sem avançar de domínio antes de confirmar o entendimento.
- **Alterado:** [`AGENTS.md`](../../AGENTS.md) — inclusão do novo arquivo de conhecimento e da nova skill na tabela de roteamento.

## Como rodar no harness
1. Abra o seu harness (por exemplo, Google Antigravity, Hermes, Claude Code, Codex ou OpenCode) diretamente na pasta raiz do projeto (onde fica o arquivo `AGENTS.md`).
2. Envie uma pergunta relacionada a certificações, matérias de faculdade, revisão ativa ou simulados.

## Exemplo de uso
> "Estou estudando para o CompTIA Security+, me explique o que está no primeiro domínio e me dê um passo a passo do que preciso aprender para o exame."

### Evidência de teste
![Teste da skill certification-study em funcionamento](../../images/teste-certification-study.jpg)

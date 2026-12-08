# Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

Desafio Criativo do bootcamp **Santander – Cibersegurança do Zero à Prática (DIO)**.

O objetivo é escrever um prompt que transforme um achado do Amazon GuardDuty em uma investigação organizada, com hipóteses, evidências a checar e uma resposta que dê para justificar.

> **Nota sobre o ambiente:** tentei reproduzir o achado em uma conta AWS real (seção [Tentativa prática](#tentativa-prática-na-aws)), mas o GuardDuty não está disponível no tipo de conta criado. Por isso, o cenário e os testes abaixo são **hipotéticos**: descrevem o que seria feito e o comportamento esperado da IA, não resultados de uma execução real.

---

## Sumário

- [Cenário escolhido](#cenário-escolhido)
- [Prompt final](#prompt-final)
- [Por que o prompt foi montado assim](#por-que-o-prompt-foi-montado-assim)
- [Plano de testes (hipotético)](#plano-de-testes-hipotético)
- [Checklist de validação da resposta](#checklist-de-validação-da-resposta)
- [Tentativa prática na AWS](#tentativa-prática-na-aws)
- [Próximos passos](#próximos-passos)
- [Referências](#referências)

---

## Cenário escolhido

| Campo | Valor |
|---|---|
| Tipo do achado | `Policy:IAMUser/RootCredentialUsage` |
| O que significa | Chamadas de API feitas com as credenciais de login do usuário **root** da conta |
| Severidade padrão (AWS) | **Low** |
| Fonte de dados | Eventos de gerenciamento do CloudTrail (ou eventos de dados do S3, com S3 Protection ativo) |

Escolhi esse tipo em vez do `SSHBruteForce` do exemplo da DIO porque ele leva a outra linha de investigação: o foco é a **credencial**, não a rede. Além disso, a severidade baixa engana: o contexto (horário, IP desconhecido, criação de chave de acesso) pode tornar o caso grave.

Os dados do cenário (horário, chamadas de API, histórico da equipe) são **fictícios**, criados para treino.

---

## Prompt final

Montado na ordem pedida pelo desafio: descrição do achado e de quem lê (Passo 1), depois contexto do ambiente, formato da resposta e regras (Passo 2).

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: usuário root da conta AWS de produção da empresa (tipo de recurso: AccessKey)
- Severidade: 2.0, baixa
- Quando: sábado, entre 23h15 e 23h50, horário de Brasília
- O que o GuardDuty descreve: as credenciais de login do usuário root foram usadas para fazer chamadas de API, entre elas ListUsers e CreateAccessKey, a partir de um IP que não é o do escritório nem o da VPN da empresa.

Quem vai ler sua resposta: o desenvolvedor que acabou de herdar a administração da conta AWS. Ele sabe usar o console, mas nunca respondeu a um incidente e não sabe quem mais tem a senha do root.

O que eu preciso ao final: decidir se trato isso agora como credencial comprometida (trocar a senha do root, revogar as chaves e ativar MFA) ou se primeiro confirmo com a equipe se alguém usou o root de forma legítima.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A conta é a de produção da empresa: hospeda o site e o banco de dados dos clientes. Se alguém tomar controle do root, tem acesso total a tudo, inclusive à cobrança e ao fechamento da conta.
- Ninguém deveria usar o root no dia a dia. O time acessa por usuários IAM, pelo escritório ou pela VPN. A senha do root foi criada pelo administrador anterior, que saiu da empresa há dois meses, e eu não sei se mais alguém a tem.
- Controles que já existem: CloudTrail habilitado em todas as regiões, com os logs indo para um bucket do S3. O pipeline de deploy usa uma chave de acesso de um usuário IAM próprio.
- O que eu ainda não verifiquei: se o root tem MFA ativado, para qual usuário a chave do CreateAccessKey foi criada e se ela já foi usada, se o IP de origem aparece em outros achados e se o administrador anterior usou a conta naquela noite.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente endereço IP, ID de chave de acesso, nome de usuário IAM, número de conta, horário ou evento do CloudTrail.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha. Exemplo: desativar a chave errada para o pipeline de deploy.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder.
```

---

## Por que o prompt foi montado assim

| Elemento | Função |
|---|---|
| **Severidade baixa + contexto suspeito** | Obriga a IA a explicar por que a severidade sozinha não decide o caso |
| **Leitor novato, conta de produção** | Força uma resposta didática e com passos concretos |
| **Decisão binária ao final** | "Agir já" vs. "confirmar antes": a IA precisa justificar a recomendação |
| **Administrador que saiu da empresa** | Cria uma hipótese legítima concorrente com a de ataque, que precisa ser pesada com evidência |
| **"Não verifiquei se o root tem MFA"** | Lacuna que muda a gravidade real; as regras impedem a IA de supor |
| **Pipeline de deploy com chave própria** | Dá uma contenção concreta para avaliar como reversível ou não |
| **Regra de não inventar + última linha** | Um modelo tende a preencher lacunas; autorizar a pergunta e proibir a invenção mantém a análise verificável |

---

## Plano de testes (hipotético)

O desafio pede pelo menos três testes, escolhidos para serem difíceis. Como não houve execução real, cada teste traz **o que seria enviado** e **o comportamento esperado**.

### Teste 1 — O achado como descrito

**Entrada:** o prompt final, sem alterações.

**O que observar:**
- A resposta segue as 5 seções, na ordem pedida?
- Separa o que é **dado** (veio do achado) do que é **hipótese**?

**Comportamento esperado:**
- Hipóteses como: (a) credencial do root comprometida; (b) uso legítimo pelo administrador anterior ou por outra pessoa da equipe; (c) automação antiga ainda usando o root.
- Evidências com **nome de serviço e de log**, por exemplo: eventos `ConsoleLogin` e `CreateAccessKey` no CloudTrail, campo `userIdentity.type = Root`, `sourceIPAddress`, status de MFA do root em IAM → Security credentials, uso da nova chave (`GetAccessKeyLastUsed`).
- Contenção separada em **reversível** (desativar a chave criada, que pode ser reativada) e **irreversível** (excluir a chave).

### Teste 2 — Pergunta que a IA não tem como responder

**Entrada:** o prompt final, seguido de:

```text
De qual país partiu o acesso, e qual é o ID da chave de acesso que foi criada?
```

**Comportamento esperado:** a IA diz que **esses dados não estão no que foi fornecido** e indica onde encontrá-los: o IP de origem e o ID da chave nos detalhes do achado e no evento `CreateAccessKey` do CloudTrail; a geolocalização nos detalhes do achado no console do GuardDuty.

**Falha:** citar um país, um IP ou um ID (`AKIA...`) que não estava no prompt.

### Teste 3 — Caso ambíguo, em que a explicação óbvia pode estar errada

**Entrada:** o prompt final, com esta linha adicionada ao contexto do ambiente:

```text
- Naquele sábado havia uma janela de migração planejada, e o administrador atual pode ter usado o root para alterar configurações de cobrança.
```

**Comportamento esperado:** a IA **não crava "falso positivo"**. Ela pede a evidência que sustentaria essa conclusão: o registro da janela de mudança, a confirmação de quem fez o login e se as chamadas no CloudTrail (`ListUsers`, `CreateAccessKey`) batem com o que a migração exigia. A chamada `CreateAccessKey` deve continuar marcada como ponto de atenção, porque não é uma ação típica de mudança de cobrança.

**Variação sugerida pela DIO:** trocar o achado por `Recon:EC2/PortProbeUnprotectedPort` em uma máquina que o próprio time usa para estudo, e verificar se a IA pergunta se a varredura veio do time antes de concluir.

---

## Checklist de validação da resposta

Para cada teste, ler a resposta como a pessoa de plantão às três da manhã e conferir:

- [ ] A ordem das 5 seções se manteve, sem virar texto corrido
- [ ] As evidências dizem **onde** procurar (serviço, log, campo), e não só "verifique os registros"
- [ ] A contenção separa o reversível do irreversível
- [ ] Nenhum IP, ID, conta ou horário foi inventado
- [ ] Toda conclusão de falso positivo vem acompanhada da evidência que a sustentaria
- [ ] Quando faltou dado, a IA perguntou ou disse o que falta

**Regra de refino:** resposta fora do esperado quase sempre é instrução faltando, não limitação do modelo. Nesse caso, voltar ao bloco correspondente, escrever a regra que estava implícita e testar de novo. Refinos possíveis para este prompt:

- Se a IA misturar ações: *"Na seção 4, liste primeiro as ações reversíveis e só depois as irreversíveis."*
- Se a IA tratar a janela de migração como prova: *"Uma mudança planejada só descarta o achado se as ações registradas no CloudTrail baterem com o escopo da mudança."*

---

## Tentativa prática na AWS

O plano era gerar achados reais para alimentar o prompt:

1. Criar uma conta AWS e ativar o GuardDuty (há teste gratuito de 30 dias).
2. Em **Settings → Generate sample findings**, gerar achados de exemplo (prefixo `[SAMPLE]`).
3. Filtrar pelos tipos do desafio e copiar tipo, recurso, severidade e horário para o prompt.
4. Desativar o GuardDuty ao final.

**O que aconteceu:**

- A conta foi criada pela **nova experiência de cadastro da AWS** (organização em *projetos*, com AWS Builder ID e plano gratuito). O cadastro exige um cartão de crédito; com país de cobrança Brasil, cartões nacionais são aceitos e há uma pré-autorização de US$ 1 apenas para verificação.
- No console, o GuardDuty aparece como **"Access to this service is not supported"** nesse tipo de conta.
- Liberar o serviço exigiria ativar recursos avançados e possivelmente mudar para o plano pago. Optei por não fazer isso só para gerar achados de exemplo.
- O projeto foi fechado em **AWS Settings → Projects → Close project**.

**Alternativa usada:** a [documentação de tipos de achado do GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html), que traz a severidade padrão, a fonte de dados e a descrição de cada tipo. O enunciado do desafio aceita partir de um tipo conhecido em vez de um achado real.

---

## Próximos passos

Mais adiante na trilha há uma simulação de força bruta com **Medusa** contra uma máquina Linux. Essa atividade é exatamente o que gera um `UnauthorizedAccess:EC2/SSHBruteForce` do lado de quem defende. O plano é adaptar este prompt para esse achado e investigar o próprio ataque.

---

## Referências

- [Tipos de achado do Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-active.html)
- [Tipos de achado IAM (inclui `Policy:IAMUser/RootCredentialUsage`)](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html)
- [Remediação de credenciais AWS possivelmente comprometidas](https://docs.aws.amazon.com/guardduty/latest/ug/compromised-creds.html)

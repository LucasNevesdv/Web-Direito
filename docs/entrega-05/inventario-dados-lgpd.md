# Entrega 5 — Inventário de dados e análise inicial de LGPD

**Responsável:** Matheus Pimenta · **Item do pacote final:** 17

## 1. Escopo e agentes de tratamento

O inventário considera o MVP da entrega, a partir do [resumo técnico](dados-armazenados.md), do [modelo de dados](../../src/backend/prisma/schema.prisma) e dos fluxos implementados. As regras comerciais abaixo são propostas para a empresa simulada; não indicam que há hospedagem comercial, contratos com escritórios ou procedimentos automáticos já implantados.

Na operação SaaS proposta, o **escritório é controlador** dos dados de clientes, envolvidos e demandas, porque define as finalidades do atendimento jurídico. O **Web-Direito atua como operador** nessas atividades, seguindo instruções documentadas. Para finalidades próprias, como administrar a relação com o contratante e proteger suas contas, a futura empresa poderá atuar como controladora. O papel é definido por atividade, não apenas pelo nome usado no contrato. Referência: [guia de agentes de tratamento da ANPD](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-orientativo-para-definicoes-dos-agentes-de-tratamento-de-dados-pessoais-e-do-encarregado).

**Lucas Marcelino Neves** será a referência interna para receber e encaminhar solicitações de privacidade na simulação. Alexandre Bortone mantém a função de segurança, conformidade e infraestrutura prevista na [formalização](formalizacao.md). A indicação de uma referência interna não equivale à nomeação formal de encarregado. A identidade do prestador e um canal comercial acessível deverão ser publicados antes da operação real.

## 2. Inventário por atividade

Todos os grupos abaixo podem conter dados pessoais. Um nome de escritório pode identificar uma pessoa natural; vínculos, datas e identificadores também podem permitir identificação indireta. CPF e dados financeiros não são automaticamente dados sensíveis na definição legal, mas exigem proteção. Textos livres e arquivos podem conter saúde, religião, biometria ou outras categorias sensíveis, além de informações de crianças e adolescentes.

| ID | Grupo e registros | Dados e titulares | Origem e finalidade | Local e destinatários previstos |
| --- | --- | --- | --- | --- |
| D01 | Escritório, usuários e vínculos (`Office`, `User`, `Membership`, `MembershipHistory`) | Nome do escritório; nome, e-mail, hash da senha, situação, papel, permissões e histórico dos membros | Cadastro pelo responsável e administração da equipe; identificar o contexto e controlar acesso | PostgreSQL; próprio usuário e gestores nas operações autorizadas. Hash de senha não é exibido pela API. |
| D02 | Sessões e seleção de escritório (`Session`, `OfficeSelection`) | Usuário, escritório, navegador, dispositivo, IP mascarado, atividade, hashes de tokens, expiração e revogação | Acesso e troca de contexto; autenticar e permitir encerramento de sessões | PostgreSQL e navegador; usuário e serviços de autenticação. IP mascarado continua sendo tratado como dado pessoal. |
| D03 | Recuperação (`PasswordRecovery`, `RecoveryEmailJob`) | Usuário, hash do token, validade, uso, tentativas e situação do envio; e-mail para entrega | Solicitação de redefinição e fila de envio; recuperar acesso | PostgreSQL; provedor SMTP ou Resend recebe destinatário e mensagem com link temporário. |
| D04 | Limitação de requisições (`RateLimitBucket`) | Chave derivada por HMAC de identificadores como IP/e-mail, escopo, contador e expiração | Requisições à aplicação; conter tentativas abusivas | PostgreSQL; serviço de segurança. A chave derivada não é apresentada como anonimização irreversível. |
| D05 | Clientes e contatos (`Client`, `ClientContact`, `ClientTimelineEvent`) | Nome, nome social/razão social, CPF/CNPJ, contatos, endereço, observações, responsável e histórico; clientes e pessoas relacionadas | Cadastro pela equipe do escritório; organizar atendimento e contatos | PostgreSQL; membros autorizados do mesmo escritório. |
| D06 | Casos e participantes (`LegalCase`, `CaseClient`, `CaseTeamMember`, `CaseParty`, `CaseTimelineEvent`) | Título, descrição, natureza, área, prioridade, situação, valores, equipe, partes, CPF/CNPJ, OAB, contatos e histórico | Informações inseridas pelo escritório; conduzir a demanda | PostgreSQL; equipe autorizada. Partes contrárias e outros terceiros também são titulares de dados. |
| D07 | Processos (`LegalProcess`, `ProcessMovement`) | Número CNJ, tribunal, comarca, vara, instância, fase e movimentações registradas manualmente | Cadastro do escritório; acompanhar processos | PostgreSQL; membros autorizados. O número CNJ não torna todo conteúdo público; pode haver segredo de justiça e informações restritas. |
| D08 | Tarefas e prazos (`Task`, `TaskChecklistItem`, `TaskHistory`, `JudicialDeadline`, `JudicialDeadlineHistory`) | Textos, datas, vínculos, responsáveis, revisor, situação, checklist, confirmação e histórico | Organização interna e controle do trabalho | PostgreSQL; membros conforme permissões; títulos podem integrar lembretes por e-mail. |
| D09 | Agenda (`Appointment`, `AppointmentParticipant`, `AppointmentHistory`, `AppointmentReminder`) | Título, descrição, tipo, início/fim, local/link remoto, participantes, vínculos e histórico | Cadastro de compromissos e audiências; organizar a agenda e lembretes internos | PostgreSQL; membros conforme permissões. O lembrete próprio da agenda é interno; não implica integração com calendários externos. |
| D10 | Notificações (`Notification`) | Destinatário, tipo, título, datas, situação e vínculo com tarefa ou prazo | Rotina de lembretes; avisar a equipe | PostgreSQL e provedor de e-mail configurado, quando houver envio. |
| D11 | Documentos (`Document`, `DocumentVersion`, `DocumentEvent`) | Conteúdo, nome, descrição, categoria, confidencialidade, autor, versões, tamanho, tipo, hash e eventos de acesso | Upload pela equipe; guardar e consultar documentos vinculados | Metadados no PostgreSQL; arquivos em armazenamento compatível com S3. Acesso conforme escritório, papel e regra de confidencialidade. |
| D12 | Auditoria (`AuditLog`) | Autor, escritório quando identificado, ação, entidade, valores anteriores/atuais, metadados e data | Operações da aplicação; rastreabilidade e investigação | PostgreSQL; proprietário e administrador na consulta do escritório. Falhas sem usuário identificado podem ficar sem escritório e exigem acesso técnico restrito ao banco. |

O cadastro operacional não contempla, por si só, cobranças, cartões ou notas fiscais. Dados de futuros contratos, faturamento e suporte deverão ser acrescentados ao inventário quando esses fluxos forem definidos. Registros das entrevistas e testes acadêmicos, mantidos fora do MVP, não são tabelas do sistema e devem ter guarda e acesso próprios.

## 3. Finalidades e hipóteses legais

As hipóteses abaixo orientam a simulação e precisam corresponder à finalidade concreta. Não se presume que o consentimento do usuário do sistema autoriza todo tratamento de dados de terceiros. Referência: [LGPD, arts. 6º, 7º, 11 e 14](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm).

| Atividade | Enquadramento inicial | Condição de aplicação |
| --- | --- | --- |
| D01–D03: conta, acesso e recuperação | Execução de contrato ou procedimentos preliminares quando o titular for parte; para membros convidados, avaliar a relação com o escritório e eventual legítimo interesse | Identificar quem decide cada operação; acesso necessário não autoriza marketing. |
| D04 e segurança em D02/D12 | Legítimo interesse para dados não sensíveis, mediante necessidade, balanceamento e salvaguardas; obrigação legal quando houver norma específica | Documentar a avaliação. Legítimo interesse não é fundamento para dados sensíveis. |
| D05–D11: atendimento, demandas e documentos | Execução contratual quando cabível; exercício regular de direitos; cumprimento de obrigação legal/regulatória quando aplicável | A definição cabe ao escritório controlador. Uma parte contrária não se torna parte do contrato apenas por estar cadastrada. |
| Conteúdo sensível em D05–D12 | Hipótese específica do art. 11, como exercício regular de direitos ou obrigação legal, conforme o caso | Restringir ao necessário; não reutilizar conteúdo para outra finalidade incompatível. |
| Crianças e adolescentes | Melhor interesse e requisitos aplicáveis ao tratamento, além da hipótese legal pertinente | O público usuário adulto não impede que um caso jurídico envolva menores. |
| Históricos, auditoria e conservação após encerramento | Segurança, exercício de direitos ou obrigação específica, conforme conteúdo e finalidade | Conservar apenas o necessário e documentar a justificativa; imutabilidade técnica não autoriza guarda indefinida. |

## 4. Fluxos, acesso e compartilhamento

O fluxo principal é **navegador → API → PostgreSQL**. Uploads passam pela API e seguem para armazenamento compatível com S3; o banco conserva as referências e os metadados. Recuperação e lembretes de tarefas/prazos podem seguir para SMTP ou Resend, conforme a configuração. Nenhuma dessas opções comprova, sozinha, que um fornecedor foi contratado ou que os dados estão hospedados no Brasil.

O sistema valida o escritório ativo e as permissões nas operações de negócio. Isso não elimina a necessidade de restringir acessos administrativos à infraestrutura: um operador com credenciais de banco ou armazenamento tem um nível de acesso diferente do usuário da interface. Na operação proposta, acessos de suporte devem ter finalidade registrada e se limitar ao indispensável.

Antes de contratar hospedagem, arquivos ou e-mail, registrar fornecedor, país/região, subprocessadores, medidas de segurança, regras de devolução/eliminação e responsabilidades por incidentes. Caso haja transferência internacional, adotar um mecanismo aplicável da LGPD e da [Resolução CD/ANPD nº 19/2024](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024). Não foi declarada transferência ou contratação específica nesta entrega.

## 5. Retenção e encerramento

| Grupo | Comportamento do MVP | Regra proposta para a operação |
| --- | --- | --- |
| D01, D05–D11 | Há inativação em fluxos de negócio e preservação de históricos; não há procedimento geral de eliminação definitiva | Durante o atendimento e pelo período justificado pelo controlador; ao encerrar a relação, aplicar a devolução e a avaliação de conservação abaixo. |
| D02 | Tokens têm validade e sessões podem ser revogadas; isso não apaga automaticamente todos os registros de sessão | Definir conservação de registros de segurança separadamente da duração da autenticação. |
| D03 | Token de recuperação de uso único válido por 30 minutos; limpeza dos trabalhos da fila em estado enviado ou falha (`SENT`/`FAILED`), com retenção padrão de sete dias, configurável | Não estender a regra da fila a todos os registros de recuperação, contas ou dados do escritório. |
| D04 | Contadores expiram conforme a janela; rotina remove registros expirados em lotes | Manter a retenção limitada à finalidade de prevenção de abuso. |
| D08, D11 e D12 | Históricos/eventos abrangidos pelas regras de auditoria são protegidos contra alteração e exclusão pela aplicação | Definir procedimento específico para pedidos de titulares, retenção justificada e eliminação/anonimização quando cabível, incluindo cópias históricas. |
| Cópias de segurança | Não há política completa de backup e restauração implantada documentada no repositório | Definir frequência, acesso, ciclo de descarte e restauração testada antes da operação; a regra deve alcançar banco e arquivos. |

Na simulação comercial, o escritório terá **30 dias após o cancelamento para solicitar a exportação e combinar a devolução dos arquivos**. Pedidos recebidos nesse prazo deverão ser preservados até a conclusão da devolução acordada. Após essa etapa, o controlador e o prestador deverão identificar o que pode ser eliminado e o que deve ser conservado por motivo documentado, com acesso restrito e prazo vinculado à obrigação ou finalidade. A janela não é um prazo universal de guarda nem substitui o atendimento de direitos durante o contrato.

O MVP ainda precisa de procedimento de encerramento que execute essa regra; a pendência de retenção permanece descrita em [P-008](../../src/docs/business-rules.md). Criar esta documentação não implementa a eliminação e não autoriza remover manualmente históricos ou desativar suas proteções.

Na futura oferta econômica por pessoa jurídica, avaliar também a guarda de registros de acesso a aplicações pelo prazo previsto no art. 15 do [Marco Civil da Internet](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/l12965.htm). Os atuais registros de sessão com IP mascarado não comprovam, isoladamente, atendimento a essa obrigação. Ela não estabelece um prazo geral para conservar processos ou documentos jurídicos.

## 6. Direitos e exportação

O atendimento proposto compreende receber o pedido, verificar a identidade de forma proporcional, identificar o controlador competente, localizar os registros e responder com a providência ou justificativa aplicável. Pedidos sobre clientes e demandas serão encaminhados ao escritório; pedidos sobre a relação própria com a plataforma serão tratados pelo prestador. Não se deve pedir senha nem publicar documentos pessoais em issues do repositório.

A exportação administrativa atual é exclusiva do **proprietário** e gera JSON com dados do escritório, membros, tarefas, prazos, metadados/versões/eventos de documentos, auditoria e compromissos. Não inclui os arquivos binários nem os cadastros completos de clientes, casos e processos como coleções próprias. Portanto, **não equivale à portabilidade completa** nem à resposta individual a um titular. A entrega de informações a uma pessoa deve resguardar os dados de terceiros.

Fontes de implementação: [repositório de administração](../../src/backend/src/infrastructure/prisma/prisma-administration-repository.ts) e [regras de acesso à administração](../../src/backend/src/application/administration/manage-administration.ts).

## 7. Riscos e medidas

| Risco | Controle atual ou regra proposta | Limite identificado |
| --- | --- | --- |
| Acesso entre escritórios ou excesso de permissões | Validação de contexto, papéis e permissões; regra adicional para documentos confidenciais | Revisão dos acessos e proteção da infraestrutura continuam necessárias. |
| Vazamento de credenciais | Senhas em hash Argon2id; hashes de tokens no banco; renovação por cookie `HttpOnly`; acesso temporário em memória | Não significa criptografia de todo o banco ou dos arquivos. |
| Exposição em mensagens e telas | Regra proposta de títulos objetivos, minimização e uso de dados fictícios em demonstrações públicas | Lembretes podem conter títulos; a aplicação não detecta automaticamente conteúdo sensível. |
| Persistência de dados corrigidos | Identificação de históricos, versões, auditoria e cópias no atendimento do pedido | Alterar um cadastro não apaga suas cópias históricas. |
| Perda de documentos | Proposta de backup protegido e teste de restauração de banco e armazenamento | Sem política implantada, não há promessa de recuperação ou disponibilidade contínua. |
| Incidente de segurança | Fluxo proposto de contenção, preservação de evidências, avaliação e comunicação | Não há declaração de certificação de segurança ou conformidade integral. |

Em incidente, a proposta é Lucas coordenar o encaminhamento ao controlador e Alexandre apoiar a análise técnica. O operador deve informar o controlador sem demora injustificada. Quando houver risco ou dano relevante, cabe ao controlador comunicar a ANPD e os titulares nos prazos aplicáveis; a regra geral é de três dias úteis, com as condições da regulamentação. Registros de incidentes devem ser mantidos pelo prazo mínimo de cinco anos, sem transformar esse prazo em regra para todos os dados do produto. Referência: [Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html).

## 8. Documentos relacionados

- [Política de privacidade simulada](politica-privacidade.md): comunicação aos usuários e demais titulares.
- [Termos de uso simulados](termos-uso.md): responsabilidades, acesso e encerramento do serviço.
- [Síntese das seções 30 a 33 e 40](relatorio-secoes-30-33-40.md): texto para composição do relatório final.

O levantamento foi conferido em 30/11/2026. Novos campos, integrações ou finalidades exigem sua atualização.

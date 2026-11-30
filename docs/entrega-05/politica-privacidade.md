# Política de Privacidade Simulada — Web-Direito

> **Documento acadêmico simulado.** A Web-Direito Tecnologia LTDA ainda não foi constituída. Este texto descreve o MVP e as condições propostas para uma futura oferta SaaS; não declara que existe serviço comercial em operação.

**Responsável pela elaboração:** Matheus Pimenta · **Item do pacote final:** 17

## 1. A quem esta política se aplica

Esta política trata dos dados de responsáveis pelos escritórios, membros das equipes, clientes e outras pessoas cujas informações sejam inseridas no Web-Direito. A plataforma organiza clientes, casos, processos, tarefas, prazos, compromissos e documentos.

No serviço proposto, o escritório decide por que e como utilizar os dados das demandas jurídicas e atua como **controlador**. O Web-Direito executa essas operações conforme suas instruções, como **operador**. Para finalidades próprias de relacionamento com o contratante e proteção do serviço, o prestador poderá ser controlador, conforme a atividade. Essa distinção segue o [guia da ANPD sobre agentes de tratamento](https://www.gov.br/anpd/pt-br/centrais-de-conteudo/materiais-educativos-e-publicacoes/guia-orientativo-para-definicoes-dos-agentes-de-tratamento-de-dados-pessoais-e-do-encarregado).

## 2. Informações tratadas

| Categoria | Exemplos | Uso |
| --- | --- | --- |
| Cadastro e equipe | Nome, e-mail, escritório, vínculos, papéis e permissões | Criar contas e organizar os acessos |
| Autenticação e segurança | Hash da senha, identificadores de sessão, IP mascarado, dispositivo, navegador, datas e hashes de tokens | Autenticar, recuperar acesso, encerrar sessões e prevenir abuso |
| Clientes e envolvidos | Nome, CPF/CNPJ, contatos, endereço, OAB quando informada e observações | Organizar o atendimento e as pessoas relacionadas à demanda |
| Atividades jurídicas | Dados de casos e processos, textos, valores, responsáveis, tarefas, prazos, compromissos, locais e participantes | Acompanhar o trabalho do escritório |
| Documentos | Arquivos, descrições, versões, autores, metadados e eventos | Armazenar e consultar materiais vinculados |
| Comunicação e histórico | Destinatário e situação de mensagens, alterações, valores anteriores/atuais e autoria das operações | Enviar avisos e permitir rastreabilidade |

Os dados são informados pelo responsável e pela equipe do escritório, ou gerados durante o uso. Pessoas que não possuem conta também podem aparecer em clientes, contatos, documentos e processos.

Textos e arquivos podem conter dados sensíveis, informações de menores ou conteúdo protegido por sigilo. O escritório deve inserir somente o necessário e adotar a hipótese legal e as restrições adequadas. Informações de processos não são consideradas públicas apenas por conterem um número CNJ. O detalhamento está no [inventário de dados](inventario-dados-lgpd.md).

## 3. Finalidades e fundamentos

O tratamento se destina a fornecer o serviço, controlar acessos, organizar as demandas, enviar comunicações operacionais, investigar problemas e cumprir obrigações aplicáveis. As bases devem ser definidas por finalidade: execução contratual quando pertinente, exercício regular de direitos, obrigação legal ou outra hipótese adequada. Uso de legítimo interesse exige avaliação própria e não se aplica a dados sensíveis.

O escritório deve definir a hipótese específica para informações sensíveis e observar o melhor interesse quando houver crianças ou adolescentes. O aceite dos termos não equivale a consentimento genérico para todas as finalidades. A proposta não contempla venda dos dados das demandas, publicidade comportamental ou uso desses conteúdos para treinamento de modelos. Referência: [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm).

## 4. Cookie e armazenamento no navegador

O MVP utiliza o cookie `refresh_token` para renovar a sessão. Ele é `HttpOnly`, tem `SameSite=Lax` e utiliza a opção `Secure` em produção. O token de acesso permanece na memória da aplicação. A validade padrão do token de acesso é de 15 minutos, e a do token de renovação é de até sete dias, conforme a configuração.

Não foram identificados mecanismos de publicidade ou análise de audiência no frontend examinado. Se forem acrescentados, sua finalidade, fornecedores e condições de uso deverão ser informados antes da ativação. O cookie de autenticação tem finalidade operacional; bloquear esse recurso pode impedir a continuidade da sessão.

## 5. Quem pode receber os dados

Membros do escritório acessam informações conforme seus vínculos e permissões. A consulta administrativa da auditoria é restrita a proprietário e administrador; a exportação geral é exclusiva do proprietário. O conteúdo confidencial dos documentos tem regras adicionais de acesso.

O armazenamento de arquivos pode utilizar um serviço compatível com S3. Recuperação de senha e lembretes podem utilizar SMTP ou Resend. O provedor de e-mail recebe o destinatário e a mensagem; títulos de tarefas ou prazos podem aparecer nos lembretes. Por isso, convém evitar dados sensíveis nos títulos.

Na futura operação, fornecedores deverão receber apenas os dados necessários, sob condições contratuais de segurança e confidencialidade. A relação de fornecedores, localização e eventuais transferências internacionais deverá ser definida e informada antes do uso comercial. Esta entrega não afirma que os dados são mantidos exclusivamente no Brasil nem que um provedor específico foi contratado. Transferências internacionais, se necessárias, deverão seguir a [regulamentação da ANPD](https://www.gov.br/anpd/pt-br/acesso-a-informacao/institucional/atos-normativos/regulamentacoes_anpd/resolucao-cd-anpd-no-19-de-23-de-agosto-de-2024).

Também poderá haver fornecimento de informações para cumprir obrigação legal ou ordem válida, limitado ao escopo aplicável. Acesso técnico de suporte deverá ser restrito à necessidade de atendimento e devidamente registrado.

## 6. Segurança

O MVP utiliza hash Argon2id para senhas, hashes de tokens no banco, validação do escritório ativo, permissões por operação, limitação de requisições e registros de auditoria. Essas medidas reduzem riscos, mas não constituem garantia absoluta contra incidentes.

A operação comercial deverá complementar esses controles com proteção da infraestrutura, transporte seguro, gestão de credenciais, manutenção e cópias de segurança com restauração testada. A documentação atual não comprova criptografia integral do banco e dos arquivos, rotina completa de backup ou certificação de segurança.

## 7. Conservação, devolução e eliminação

Os dados serão mantidos enquanto necessários à finalidade, ao contrato ou a uma obrigação que justifique a conservação. O encerramento de uma conta não significa que todo registro deva ser imediatamente apagado, nem autoriza guarda sem prazo ou justificativa.

Na simulação comercial, o escritório terá **30 dias após o cancelamento para solicitar a exportação e combinar a devolução dos arquivos**. Pedidos apresentados no prazo serão preservados até a conclusão da devolução acordada. Depois dessa etapa, a conservação remanescente deverá ter motivo, acesso e prazo definidos; os demais dados deverão ser eliminados ou anonimizados por procedimento apropriado. A mesma avaliação deve alcançar versões, históricos, auditoria e cópias de segurança.

**Limite do MVP:** a aplicação utiliza inativação em diversos fluxos e ainda não dispõe de eliminação definitiva geral. A exportação atual em JSON não inclui os arquivos anexados nem as coleções completas de clientes, casos e processos. O atendimento de devolução ou de um pedido individual poderá exigir um procedimento adicional; não é prometida portabilidade completa por um único botão.

## 8. Direitos e contato

O titular poderá solicitar confirmação de tratamento, acesso, correção, informações sobre compartilhamento e as demais medidas previstas em lei, incluindo anonimização, bloqueio, eliminação, portabilidade, oposição ou revogação de consentimento quando cabíveis. Eventual conservação obrigatória ou impossibilidade de atendimento deverá ser explicada. A resposta precisa proteger informações de terceiros e verificar a identidade de maneira proporcional.

Para dados de clientes ou demandas, o primeiro contato é o escritório responsável. O prestador deverá auxiliá-lo quando a solicitação depender da plataforma.

**Referência interna da simulação:** Lucas Marcelino Neves, responsável por receber e encaminhar os pedidos, com apoio técnico de Alexandre Bortone quando necessário. **O canal comercial de contato ainda não está definido** e deverá ser divulgado junto à identificação do prestador antes da operação real. Esta referência não representa nomeação formal de encarregado. Não devem ser enviados senhas, documentos pessoais ou conteúdos de processos por issues públicas do repositório.

## 9. Incidentes e atualizações

Em caso de incidente, a proposta prevê contenção, avaliação do impacto, preservação de evidências e comunicação ao controlador. Quando aplicável, o controlador comunicará a ANPD e as pessoas afetadas conforme a [Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html).

Esta política deverá ser atualizada se houver mudança relevante de finalidade, fornecedores, funcionalidades ou regras de conservação. Na operação comercial, a versão vigente e as alterações relevantes deverão ser disponibilizadas de forma acessível. A publicação deste arquivo no repositório não implementa sua exibição nem um fluxo de aceite na aplicação.

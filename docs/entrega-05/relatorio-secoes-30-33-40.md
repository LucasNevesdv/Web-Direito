# Texto para o Relatório Final — Seções 30 a 33 e 40

> Texto-resumo para composição do relatório final. O detalhamento está em [marca-pi.md](marca-pi.md), [licencas.md](licencas.md), [inventario-dados-lgpd.md](inventario-dados-lgpd.md), [politica-privacidade.md](politica-privacidade.md) e [termos-uso.md](termos-uso.md). A empresa e os documentos comerciais são simulados; a pesquisa de marca e a inspeção das dependências foram realizadas sobre o projeto.

**Responsável:** Matheus Pimenta

---

## 30. Marca e propriedade intelectual

O nome adotado no projeto é **Web-Direito**. Em 30/11/2026, foram realizadas buscas na base de produção do INPI, sem restrição de classe: WEBDIREITO, WEB-DIREITO e WEB DIREITO na modalidade exata, além de WEBDIREIT na modalidade radical. As quatro consultas não retornaram resultados. A base informava atualização até 24/11/2026.

O resultado é preliminar e não garante o registro. Ainda é necessário verificar semelhanças fonéticas, gráficas e conceituais, afinidade de serviços e distintividade. Os termos “Web” e “Direito” fazem referência ao meio e ao segmento, o que merece atenção no exame da marca.

A classe prioritária considerada é a **42**, por abranger SaaS. A classe 9 seria avaliada para software distribuído como produto instalável; a classe 45 não corresponde à oferta atual, pois a empresa não presta advocacia. A recomendação inicial é estudar a apresentação nominativa, condicionada à análise de registrabilidade. Não houve depósito, pagamento ou concessão de registro. Fontes: [busca do INPI](https://www.gov.br/inpi/pt-br/servicos/marcas/busca) e [Classificação de Nice de 2026](https://www.gov.br/inpi/pt-br/servicos/marcas/classificacao-marcas/Caputs_enotas_NCL_13_2026.pdf).

## 31. Titularidade e proteção do software

A proteção autoral do programa independe de registro, conforme a [Lei nº 9.609/1998](https://www.planalto.gov.br/ccivil_03/leis/l9609.htm). O registro no INPI pode complementar a documentação de autoria e titularidade, mediante identificação da versão, conservação do material e cumprimento do procedimento próprio. Ele não substitui o registro da marca.

O acordo de fundadores prevê a futura organização dos direitos na sociedade. Como a empresa não foi constituída e os instrumentos são simulados, não se declara uma cessão já efetivada. Antes de explorar o produto comercialmente, é necessário identificar as contribuições e materiais de terceiros e verificar o enquadramento na [Política de Inovação da UFLA](https://new.ufla.br/images/legislacao/Politica_Inovacao_UFLA_Portaria_Reitoria_n_163_2020.pdf), com apoio da DINTEC/NINTEC. A participação societária não substitui a comprovação da titularidade.

O projeto adotou **direitos reservados** para o código e a documentação originais. O [LICENSE](../../LICENSE) preserva exceções legais, permissões próprias da plataforma de publicação e as licenças dos componentes de terceiros. A proposta SaaS concede acesso ao serviço, sem transferir o código ao cliente.

## 32. Licenças e dependências tecnológicas

O levantamento confrontou os manifestos do workspace, backend e frontend, o `pnpm-lock.yaml` e os metadados instalados. Foram identificadas **485 combinações de nome e versão** na instalação Windows examinada, todas presentes no arquivo travado. O conjunto inclui desenvolvimento e testes, não apenas componentes da aplicação em produção.

Predominam MIT (378), Apache-2.0 (45), ISC (26), BSD-2-Clause (14) e BSD-3-Clause (11). Os demais casos e as versões das dependências diretas estão em [licencas.md](licencas.md). Merecem atenção as alternativas de licença em `@zone-eu/mailsplit` e `type-fest`, os dados CC-BY-4.0 de `caniuse-lite` e a implementação nativa de Argon2, com licença distinta do pacote JavaScript.

As dependências diretas identificadas permitem a composição com código próprio reservado, desde que sejam cumpridas suas condições. Uma distribuição deve preservar licenças, atribuições e avisos aplicáveis. A licença da biblioteca cliente não substitui os termos do serviço externo: isso vale para armazenamento e e-mail. O MinIO comunitário, quando utilizado, requer análise própria da AGPL. O levantamento não corresponde a uma certificação de toda distribuição futura nem a uma auditoria de vulnerabilidades.

## 33. Inventário de dados e análise inicial de LGPD

O inventário identifica doze grupos: cadastro/equipe; sessões; recuperação de senha; limitação de requisições; clientes/contatos; casos/participantes; processos; tarefas/prazos; agenda; notificações; documentos; auditoria. Dados estruturados ficam no PostgreSQL e arquivos em armazenamento compatível com S3. Mensagens podem passar pelo provedor SMTP ou Resend configurado.

Na operação proposta, o escritório controla o tratamento relacionado às demandas jurídicas, e o prestador atua como operador dessas atividades. Para suas finalidades próprias, o prestador poderá atuar como controlador. As hipóteses legais devem ser definidas por finalidade; o consentimento de um usuário não autoriza genericamente o uso de dados de todos os envolvidos. Textos livres, documentos e históricos podem conter dados sensíveis, informações de menores e conteúdo sigiloso.

O MVP possui controles de acesso e rastreabilidade, mas ainda não tem eliminação definitiva geral. Sua exportação administrativa em JSON não inclui arquivos binários nem as coleções completas de clientes, casos e processos. Por isso, ela não foi apresentada como portabilidade integral.

A proposta comercial prevê **30 dias após o cancelamento para solicitar a exportação e combinar a devolução dos arquivos**. A conservação posterior dependerá de justificativa e prazo próprios, abrangendo também históricos e cópias. Lucas Marcelino Neves será a referência interna para encaminhamento de pedidos; o canal comercial deverá ser definido antes da operação real. As condições estão na [política de privacidade](politica-privacidade.md) e nos [termos de uso](termos-uso.md), ambos simulados.

## 40. Privacidade, segurança, acessibilidade e ética

### Privacidade e segurança

Os controles observados incluem senhas em hash Argon2id, hashes de tokens no banco, renovação por cookie `HttpOnly`, validação do escritório ativo, permissões e trilha de auditoria. Eles não equivalem a uma declaração de conformidade integral ou de invulnerabilidade. Permanecem necessários, para a oferta comercial, procedimentos de retenção e atendimento a titulares, configuração segura de fornecedores, backup e restauração testada.

Em incidentes, a proposta é Lucas coordenar o encaminhamento ao controlador, com apoio técnico de Alexandre. Devem ser avaliados impacto, contenção e comunicações aplicáveis. A [Resolução CD/ANPD nº 15/2024](https://bibliotecadigital.mj.gov.br/bitstream/1/12879/2/RES_ANPD_2024_15.html) orienta a comunicação e a documentação de incidentes.

### Acessibilidade

A interface utiliza navegação com identificação acessível, como `aria-label` e `aria-current`, no [componente compartilhado](../../src/frontend/src/shared/ui.tsx). Esses recursos são pontuais e não comprovam conformidade completa. Adota-se como referência de evolução o nível AA das [WCAG 2.2](https://www.w3.org/TR/WCAG22/), com atenção a:

- operação por teclado e foco visível, inclusive em formulários e diálogos;
- nomes e instruções compreensíveis para campos e botões;
- erros identificados por texto e associados aos campos;
- contraste e informação que não dependa apenas de cor;
- ampliação e reorganização do conteúdo em telas menores;
- leitura compreensível de tabelas, listas e estados da agenda.

Não se declara certificação WCAG com base apenas nos testes automatizados ou na existência de atributos de acessibilidade.

### Ética e responsabilidade profissional

O sistema organiza informações e atividades; a decisão jurídica e a conferência de prazos permanecem com os profissionais do escritório. O uso de tecnologia não afasta o dever de sigilo previsto no [Código de Ética e Disciplina da OAB](https://www.oab.org.br/leisnormas/legislacao/resolucoes/02-2015).

Na apresentação pública do produto, devem ser usados dados fictícios de demonstração e evitados documentos ou informações que identifiquem pessoas dos atendimentos. Registros reais dos testes acadêmicos devem conservar sua finalidade e acesso restrito, sem exposição desnecessária dos participantes. A proposta não inclui venda de dados das demandas nem seu uso para publicidade ou treinamento de modelos.

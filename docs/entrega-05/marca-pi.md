# Entrega 5 — Marca e propriedade intelectual

**Responsável:** Matheus Pimenta · **Item do pacote final:** 16

O Web-Direito é um software de gestão para pequenos escritórios de advocacia. A proposta empresarial considera a **Web-Direito Tecnologia LTDA**, ainda simulada, conforme a [formalização](formalizacao.md). A pesquisa abaixo subsidia essa proposta; não representa depósito ou concessão de registro.

## 1. Busca preliminar da marca

A consulta foi realizada em **30/11/2026**, na base de produção de marcas do INPI, acessada pelo [serviço oficial de busca](https://www.gov.br/inpi/pt-br/servicos/marcas/busca). O sistema informava atualização da base até **24/11/2026**. As consultas usaram o campo **Marca**, sem restrição de classe de Nice.

| Expressão pesquisada | Modalidade | Resultado exibido | Horário de Brasília |
| --- | --- | --- | --- |
| WEBDIREITO | Exata | Nenhum resultado encontrado | 15:52:20 |
| WEB-DIREITO | Exata | Nenhum resultado encontrado | 15:53:48 |
| WEB DIREITO | Exata | Nenhum resultado encontrado | 15:53:58 |
| WEBDIREIT | Radical | Nenhum resultado encontrado | 15:54:07 |

Para repetir a pesquisa, acessar a busca de marcas, continuar sem identificação, selecionar a pesquisa por marca e informar cada expressão com a modalidade indicada. Os resultados dependem da atualização da base e da sessão de consulta; o endereço da página de resultados não constitui um certificado permanente.

**Conclusão:** as quatro pesquisas não localizaram anterioridades para essas expressões. Isso permite manter o nome como hipótese do projeto, mas não comprova disponibilidade jurídica. A consulta não esgota semelhanças fonéticas, gráficas, conceituais ou afinidade entre produtos e serviços. Antes de um depósito real, será necessário ampliar essas buscas, examinar eventuais processos próximos e verificar o nome empresarial e o domínio separadamente.

## 2. Classe e apresentação da marca

A classificação depende do que será oferecido, e não apenas do público de advogados. A [Classificação de Nice, 13ª edição de 2026](https://www.gov.br/inpi/pt-br/servicos/marcas/classificacao-marcas/Caputs_enotas_NCL_13_2026.pdf), orienta o seguinte enquadramento inicial:

| Classe | Relação com o projeto | Encaminhamento |
| --- | --- | --- |
| **42** | Software como serviço (SaaS), desenvolvimento e serviços de software | Prioridade para a oferta de gestão acessada pelo navegador. A especificação deve descrever o serviço efetivamente prestado. |
| **9** | Programas gravados ou baixáveis | Avaliar se houver distribuição de uma versão instalável como produto; a existência do código no repositório não exige, por si só, esse pedido. |
| **45** | Serviços jurídicos | Não corresponde ao objeto atual: o Web-Direito fornece tecnologia e não presta advocacia. |

Os CNAEs da [formalização](cnaes.md) e as classes de marcas têm finalidades distintas. Não há correspondência automática entre eles.

| Apresentação | Vantagem | Limite |
| --- | --- | --- |
| Nominativa — nome em si | Mantém a proteção pretendida do nome independente de mudanças na identidade visual | Depende da distintividade da expressão e da análise de anterioridades. |
| Mista — nome e composição visual | Protege o conjunto apresentado | Não garante exclusividade isolada sobre palavras descritivas; alterações relevantes do conjunto podem exigir novo pedido. |

Para o projeto, a recomendação é estudar primeiro o pedido **nominativo na classe 42**, condicionado à análise de distintividade. “Web” e “Direito” remetem ao meio e ao segmento, o que exige cuidado com o caráter descritivo do conjunto. Uma apresentação mista não deve ser tratada como solução automática para esse risco. A [Lei nº 9.279/1996, especialmente arts. 124 e 129](https://www.planalto.gov.br/ccivil_03/leis/l9279.htm), disciplina os impedimentos e a aquisição da propriedade da marca pelo registro.

Nome empresarial, domínio e marca são registros diferentes. Nenhum domínio foi declarado adquirido neste levantamento. O fluxo de uma eventual solicitação inclui definir titular e especificação, conferir as taxas vigentes, protocolar o pedido e acompanhar as publicações e exigências do INPI. Não foi realizado pagamento ou protocolo. Referência: [guia de marcas do INPI](https://www.gov.br/inpi/pt-br/servicos/marcas/guia-basico).

## 3. Titularidade do software

O [acordo de fundadores](acordo-fundadores.md) prevê a organização dos direitos patrimoniais na futura sociedade. Como o contrato é simulado e a empresa não foi constituída, essa previsão não comprova uma cessão já efetivada.

Para formalizar a exploração comercial, será necessário identificar os autores e as contribuições, distinguir materiais próprios de materiais de terceiros e documentar os direitos que podem ser cedidos. A divisão societária de 20% por fundador não substitui essa verificação. Dados pessoais de clientes, usuários e terceiros não se tornam propriedade intelectual da empresa por estarem armazenados na plataforma.

Também precisa ser verificado o vínculo institucional. O art. 14 da [Política de Inovação da UFLA — Portaria nº 163/2020](https://new.ufla.br/images/legislacao/Politica_Inovacao_UFLA_Portaria_Reitoria_n_163_2020.pdf) trata de criações desenvolvidas com recursos ou no âmbito da universidade. Não é possível concluir apenas pelo histórico do Git quem detém todos os direitos patrimoniais. Antes de uma cessão ou registro real, a equipe deve esclarecer com a [DINTEC/NINTEC](https://dintec.ufla.br/sou-pesquisador-3/) o enquadramento do trabalho e os instrumentos necessários. Isso preserva a ressalva já feita no acordo de fundadores.

## 4. Proteção e registro do programa

A [Lei nº 9.609/1998](https://www.planalto.gov.br/ccivil_03/leis/l9609.htm) protege o programa de computador pelo regime autoral, independentemente de registro. O registro de software e o registro da marca protegem objetos diferentes: o primeiro se relaciona ao programa; o segundo, ao sinal que identifica produtos ou serviços.

O registro no INPI pode reforçar a documentação de autoria e titularidade. Para uma solicitação real, a equipe deverá:

1. definir legitimamente os autores e o titular, incluindo a análise institucional;
2. identificar uma versão do código e conservar o respectivo histórico de desenvolvimento;
3. preparar o resumo digital (*hash*) do material e manter íntegra a versão que o originou;
4. atender aos documentos, assinaturas e demais exigências do e-Software;
5. guardar o material original e o comprovante do pedido, acompanhando o processo.

O histórico de commits ajuda a registrar contribuições, mas não substitui instrumentos de cessão. Não há registro de software efetuado por meio desta entrega. Procedimento consultado: [guia de programas de computador do INPI](https://www.gov.br/inpi/pt-br/servicos/programas-de-computador/guia-basico).

## 5. Regime escolhido

O código original será mantido com **direitos reservados**, conforme o [LICENSE](../../LICENSE). A opção é compatível com a proposta de SaaS por assinatura: o cliente recebe autorização de acesso ao serviço, sem adquirir o código-fonte. As dependências continuam sujeitas às respectivas licenças, detalhadas em [licencas.md](licencas.md).

A publicação do repositório no GitHub permite visualização e fork nos termos da plataforma; não equivale a adotar MIT ou outra licença aberta. Referência: [licenciamento de repositórios no GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository).

As fontes e a base de marcas foram consultadas em 30/11/2026. A pesquisa de anterioridade deve ser atualizada antes de um pedido real.

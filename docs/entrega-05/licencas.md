# Entrega 5 — Licenças e dependências tecnológicas

**Responsável:** Matheus Pimenta · **Seção do relatório final:** 32

## 1. Licença do projeto

O Web-Direito mantém **direitos reservados** sobre seu código e documentação originais, conforme o [LICENSE](../../LICENSE). Não foi adotada licença MIT, Apache ou outra licença aberta para o projeto como um todo. O acesso ao futuro serviço por assinatura será disciplinado pelos [termos de uso](termos-uso.md); isso não transfere o código-fonte ao escritório.

Essa decisão não altera as licenças das bibliotecas utilizadas. Cada componente de terceiros conserva suas permissões, condições e avisos. A situação da titularidade e da futura cessão à empresa está em [marca-pi.md](marca-pi.md).

## 2. Método e alcance do levantamento

Foram confrontados os três manifestos — [workspace](../../src/package.json), [backend](../../src/backend/package.json) e [frontend](../../src/frontend/package.json) — com o [pnpm-lock.yaml](../../src/pnpm-lock.yaml) e os metadados dos pacotes instalados. As versões abaixo são as resolvidas no projeto, não apenas os intervalos declarados nos manifestos.

A inspeção de 30/11/2026 encontrou **485 combinações distintas de nome e versão** na instalação local Windows, todas presentes no arquivo de dependências travadas. O campo `license` estava preenchido em todas. Esse número inclui dependências diretas, transitivas e ferramentas de desenvolvimento; não representa 485 componentes enviados ao navegador. Pacotes opcionais de outras plataformas e todos os arquivos incorporados internamente por terceiros não foram inventariados individualmente.

Os textos `LICENSE` dos pacotes e eventuais arquivos `NOTICE` prevalecem sobre o resumo. O componente nativo incorporado por `argon2` foi conferido separadamente, pois sua licença não é descrita apenas pela licença do pacote JavaScript.

## 3. Dependências diretas

### Backend — execução

| Componente | Versão | Licença declarada | Uso |
| --- | --- | --- | --- |
| `@aws-sdk/client-s3` | 3.1149.0 | Apache-2.0 | Acesso ao armazenamento de arquivos |
| `@aws-sdk/lib-storage` | 3.1149.0 | Apache-2.0 | Envio de arquivos |
| `@fastify/cookie` | 11.1.2 | MIT | Cookie de autenticação |
| `@fastify/multipart` | 9.4.0 | MIT | Recebimento de uploads |
| `@prisma/client` | 6.19.3 | Apache-2.0 | Acesso ao PostgreSQL |
| `argon2` | 0.44.0 | MIT | Hash de senhas; componente C com licença própria descrita adiante |
| `dotenv` | 16.6.1 | BSD-2-Clause | Configuração do ambiente |
| `fastify` | 5.12.5 | MIT | Servidor HTTP |
| `jose` | 6.2.12 | MIT | Tokens de autenticação |
| `nodemailer` | 10.0.13 | MIT-0 | Envio por SMTP |
| `resend` | 6.31.0 | MIT | Cliente do serviço de e-mail |
| `zod` | 3.25.76 | MIT | Validação de dados |

### Frontend — interface e construção

| Componente | Versão | Licença declarada | Uso |
| --- | --- | --- | --- |
| `react` | 18.3.1 | MIT | Interface |
| `react-dom` | 18.3.1 | MIT | Renderização no navegador |
| `@vitejs/plugin-react` | 4.7.0 | MIT | Construção e desenvolvimento |
| `autoprefixer` | 10.6.1 | MIT | Processamento de estilos |
| `postcss` | 8.5.28 | MIT | Processamento de estilos |
| `tailwindcss` | 3.4.19 | MIT | Estilos da interface |
| `vite` | 5.4.21 | MIT | Servidor de desenvolvimento e construção |

Os cinco últimos aparecem em `dependencies` no manifesto do frontend, mas cumprem funções de desenvolvimento ou construção. Essa classificação não significa que o servidor Vite será utilizado como servidor de produção.

### Desenvolvimento, tipos e testes

| Componente | Versão | Licença declarada | Local |
| --- | --- | --- | --- |
| `@typescript-eslint/eslint-plugin` | 8.70.0 | MIT | Workspace |
| `@typescript-eslint/parser` | 8.70.0 | MIT | Workspace |
| `eslint` | 8.57.1 | MIT | Workspace |
| `typescript` | 5.9.3 | Apache-2.0 | Workspace, backend e frontend |
| `@types/node` | 22.20.4 | MIT | Backend |
| `@types/nodemailer` | 8.0.2 | MIT | Backend |
| `mailparser` | 3.9.32 | MIT | Backend |
| `prisma` | 6.19.3 | Apache-2.0 | Backend |
| `smtp-server` | 3.19.16 | MIT-0 | Backend |
| `tsx` | 4.23.15 | MIT | Backend |
| `vitest` | 2.1.9 | MIT | Backend e frontend |
| `@testing-library/react` | 16.3.3 | MIT | Frontend |
| `@testing-library/user-event` | 14.6.7 | MIT | Frontend |
| `@types/react` | 18.3.31 | MIT | Frontend |
| `@types/react-dom` | 18.3.7 | MIT | Frontend |
| `jsdom` | 26.1.0 | MIT | Frontend |

## 4. Dependências transitivas e casos específicos

| Identificador declarado | Quantidade de pacotes instalados |
| --- | ---: |
| MIT | 378 |
| Apache-2.0 | 45 |
| ISC | 26 |
| BSD-2-Clause | 14 |
| BSD-3-Clause | 11 |
| MIT-0 | 4 |
| 0BSD | 1 |
| BlueOak-1.0.0 | 1 |
| Python-2.0 | 1 |
| CC-BY-4.0 | 1 |
| Unlicense | 1 |
| MIT OR EUPL-1.1+ | 1 |
| MIT OR CC0-1.0 | 1 |
| **Total** | **485** |

Casos que merecem tratamento explícito:

- `@zone-eu/mailsplit` 5.4.19 oferece **MIT OU EUPL-1.1+**. Para este projeto, a alternativa considerada é MIT; não se trata de obrigação de aplicar simultaneamente as duas licenças.
- `type-fest` 0.20.2 oferece **MIT OU CC0-1.0**. A alternativa considerada é MIT.
- `caniuse-lite` 1.0.30001810 declara **CC-BY-4.0** para os dados de compatibilidade. Caso esses dados sejam redistribuídos, preservar a atribuição, a referência à licença e a indicação de mudanças aplicáveis. Seu uso na construção de CSS não torna todo o produto CC-BY.
- `argparse` 2.0.1 declara **Python-2.0**; `minimatch` 10.2.6, **BlueOak-1.0.0**; `fast-sha256` 1.3.0, **Unlicense**. Seus textos devem acompanhar os artefatos quando exigido pela respectiva forma de distribuição.
- O pacote JavaScript `argon2` é MIT, mas a implementação C incorporada oferece **CC0-1.0 OU Apache-2.0**. Para esta análise, considera-se a alternativa Apache-2.0, preservando seus avisos. Essa licença interna não entra como um pacote adicional na contagem.
- `nodemailer` 10.0.13 e `smtp-server` 3.19.16 declaram **MIT-0**, não MIT. Os outros dois pacotes MIT-0 identificados foram `@csstools/color-helpers` 5.1.0 e `postal-mime` 2.7.6.

## 5. Obrigações para uma distribuição

| Grupo | Conduta aplicável |
| --- | --- |
| MIT, ISC e BSD | Preservar os avisos de direitos autorais, condições e ressalvas exigidos. BSD-3-Clause também restringe o uso dos nomes dos titulares para endosso. |
| Apache-2.0 | Fornecer a licença, conservar avisos pertinentes, identificar modificações e reproduzir o conteúdo de `NOTICE` quando aplicável. |
| Licenças alternativas | Documentar a alternativa usada e cumprir suas condições. |
| Dados CC-BY-4.0 | Manter a atribuição e demais condições quando compartilhar os dados ou adaptações. |
| Outras licenças permissivas | Conferir o texto específico, sem substituir todas por um aviso genérico MIT. |

A conclusão do levantamento é que as dependências diretas identificadas permitem compor a solução com código próprio reservado, observadas suas condições. Isso não é uma certificação de toda combinação futura de componentes. Antes de distribuir um instalador, imagem ou pacote construído, devem ser reunidos os avisos correspondentes ao conteúdo efetivamente incluído, inclusive no JavaScript entregue ao navegador. Este inventário não substitui esses textos.

Fontes de interpretação: [identificadores e textos SPDX](https://spdx.org/licenses/), [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) e [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

## 6. Infraestrutura e serviços externos

As licenças dos clientes de integração não definem os termos do serviço contratado.

| Tecnologia | Tratamento |
| --- | --- |
| PostgreSQL | Usa a [PostgreSQL License](https://www.postgresql.org/about/licence/), permissiva. Preservar os avisos em eventual redistribuição. |
| Armazenamento compatível com S3 | O SDK AWS é Apache-2.0; o serviço de armazenamento tem contrato, preço, localização e política próprios. Usar esse SDK não demonstra contratação da AWS. |
| MinIO, sugerido para ambiente local | O servidor comunitário tem [licença AGPL-3.0](https://github.com/minio/minio/blob/master/LICENSE). Sua eventual distribuição ou modificação deve ser analisada separadamente; ele não é uma dependência npm MIT. A comunicação por API não autoriza concluir que todo o Web-Direito deve ser AGPL. |
| SMTP ou Resend | A licença da biblioteca permite seu uso, mas não substitui os termos do provedor nem a análise de proteção de dados. |
| Node.js e pnpm | São ferramentas do ambiente. Caso sejam incluídos em um pacote de entrega, verificar os avisos da versão distribuída e de seus componentes incorporados. |

## 7. Atualização do inventário

Quando uma dependência for adicionada ou atualizada, comparar os manifestos e o arquivo travado, conferir a licença da versão resolvida e avaliar mudanças nos avisos. A identificação pode ser reproduzida lendo `name`, `version` e `license` dos `package.json` em `src/node_modules/.pnpm`, deduplicando por nome e versão e confrontando o resultado com `src/pnpm-lock.yaml`. A instalação em outro sistema operacional pode produzir uma contagem diferente devido aos pacotes opcionais.

O levantamento de licenças não substitui avaliação de vulnerabilidades. Não foram atualizadas bibliotecas como parte desta documentação.

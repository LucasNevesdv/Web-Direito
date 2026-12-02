# Web-Direito — Plataforma SaaS de Gestão Jurídica

Projeto acadêmico desenvolvido na disciplina **Empreendedorismo em Sistemas de Informação (2026/2)** da **Universidade Federal de Lavras (UFLA)**, sob orientação do **Prof. Johnatan Oliveira**.

- **Etapa Atual:** Entrega 5 — Entrega final e pitch (01/12/2026)
- **Repositório:** [https://github.com/LucasNevesdv/Web-Direito](https://github.com/LucasNevesdv/Web-Direito)
- **Alterações após a validação:** [docs/entrega-05/alteracoes-pos-validacao.md](docs/entrega-05/alteracoes-pos-validacao.md)
- **Roteiro da demonstração:** [docs/entrega-05/roteiro-demo.md](docs/entrega-05/roteiro-demo.md)
- **Aplicação online:** não hospedada; o MVP roda localmente seguindo as instruções abaixo.
- **Vídeo de apresentação:** [Assista no YouTube](https://youtu.be/oRGvQZePTQw)

---

## Integrantes da Equipe

- Augusto Fernandes Carvalho
- Alexandre Bortone
- Lucas Marcelino Neves
- Matheus Pimenta
- Diovani Da Cruz Mangia

---

## Proposta de Valor e Problema

> **Problema:** Como pequenos escritórios de advocacia podem acompanhar demandas compartilhadas quando responsáveis, etapas de revisão, documentos e prazos estão dispersos entre mensagens, planilhas e pastas locais?
>
> **Proposta de Valor:** O **Web-Direito** ajuda pequenas equipes de advocacia a coordenar suas demandas em um fluxo único, com visibilidade clara sobre o que precisa ser feito, quem executa, quem revisa e qual é o prazo crítico, mantendo documentos, clientes e histórico integrados ao caso.

---

## Estado do MVP Funcional (100% Integrado)

O software foi desenvolvido seguindo os princípios da **Clean Architecture** e isolamento estrito multi-tenant (`Escritorio` como raiz de dados):

- **Acesso, Equipe e Sessões (`RF-001` a `RF-014`):** Autenticação JWT em memória, renovação via cookie seguro `HttpOnly` com rotação, controle multi-abas via `BroadcastChannel` e papéis de permissão (`PROPRIETARIO`, `ADMINISTRADOR`, `ADVOGADO`, `ESTAGIARIO`, `SECRETARIO`).
- **Gestão de Clientes (`RF-015` a `RF-030`):** Pessoas Físicas (CPF) e Jurídicas (CNPJ), validação algorítmica, múltiplos contatos e histórico.
- **Casos e Processos (`RF-031` a `RF-048`):** Dossiês judiciais e consultivos, validação de padrão CNJ (20 dígitos), partes contrárias e movimentações manuais.
- **Tarefas, Prazos Judiciais e Documentos (`RF-049` a `RF-077`):** Fluxo com distinção de **executor** e **revisor** (uma tarefa com revisão pendente não encerra prematuramente), checklist interno, prazos judiciais com destaque de criticidade (escalonamento a 3 dias) e versionamento incremental de documentos vinculados.
- **Agenda e Dashboard (`RF-078` a `RF-097`):** Painel operacional consolidado com alertas imediatos de prazos críticos e agenda semanal unificada com compromissos e prazos fatais.
- **Auditoria e Administração (`RF-098` a `RF-117`):** Trilha de auditoria imutável via triggers SQL no PostgreSQL.
- **Ajustes após a validação (Entrega 5):** contador de tarefas em cada aba, linha da tabela de casos clicável e atalho para anexar arquivo a partir da tarefa, já vinculado ao mesmo caso. Detalhes em [alterações pós-validação](docs/entrega-05/alteracoes-pos-validacao.md).
- **Qualidade Automatizada:** **825 testes automatizados aprovados** (662 no backend e 163 no frontend) com 0 erros de lint, typecheck e build de produção.

---

## Como Executar o Projeto Localmente

### Requisitos Prévios
- Node.js >= 20.19 ou 22+
- pnpm 9+ (`corepack enable && corepack prepare pnpm@9.15.4 --activate`)
- PostgreSQL 16+ ativo na porta 5432

### Passo a Passo

Comece na raiz do repositório. No PowerShell, use `pnpm.cmd` caso a execução de `pnpm.ps1` seja bloqueada. Para demonstrar upload, configure o armazenamento S3/MinIO conforme o [guia técnico](src/README.md); sem `S3_BUCKET`, o envio responde 503.

1. **Instalar Dependências:**
   ```bash
   cd src
   pnpm install
   ```

2. **Configurar o Backend:**
   ```bash
   # Somente se backend/.env ainda não existir:
   cp backend/.env.example backend/.env
   # Edite DATABASE_URL com os dados de acesso a um banco PostgreSQL já criado
   ```

3. **Aplicar Migrações e Gerar o Prisma Client:**
   ```bash
   pnpm --filter ./backend run configure:auth
   pnpm --filter ./backend run prisma:generate
   pnpm --filter ./backend exec prisma migrate deploy
   ```

4. **Injetar Dados de Demonstração (Mock Seed):**
   Antes do seed, execute `pnpm dev`, abra `http://localhost:5173` e cadastre o escritório e o proprietário em **Criar escritório**. Cadastre os demais membros, se necessário, e interrompa o comando com Ctrl+C. O seed adiciona 6 clientes, 4 casos, 3 processos, 4 tarefas e 3 prazos judiciais ao primeiro escritório ativo existente; não cria contas nem compromissos de agenda. Os dados usados no vídeo estão no [roteiro da demonstração](docs/entrega-05/roteiro-demo.md). Use um banco local exclusivo de demonstração:
   ```bash
   pnpm --filter ./backend run seed:dev
   ```

5. **Iniciar a Aplicação (Backend + Frontend):**
   Na raiz de `src/`:
   ```bash
   pnpm run dev
   ```
   - **Frontend:** `http://localhost:5173`
   - **Backend API:** `http://127.0.0.1:3000`

6. **Credenciais de Acesso:**
   Use o e-mail e a senha definidos no cadastro inicial. O seed não cria credenciais pré-configuradas.

---

## Síntese da Validação com Usuários (Entrega 4)

O MVP foi submetido a testes de usabilidade com 5 participantes representativos da rotina forense (Dr. Roberto - Gestor, Dra. Mariana - Advogada Plena, Camila - Assistente Administrativa, Dr. Carlos - Sócio Administrador e Lucas - Estagiário):

- **Taxa Geral de Conclusão das Tarefas:** **92%** sem intervenção direta do observador (**100%** de conclusão total).
- **Tempo Médio de Execução:** **7 minutos e 31 segundos** para todo o fluxo de ponta a ponta.
- **Validação da Hipótese de Revisão:** **100% dos participantes** compreenderam que "elaboração concluída" não encerra a demanda sem aprovação do revisor.
- **Índice de Utilidade Percebida:** **4,6 / 5,0** na escala Likert.
- **Decisão Oficial:** **Prosseguir com ajustes** rumo à Entrega 5 (Pitch final em 01/12/2026).

Consulte o relatório completo com todas as fichas individuais em [docs/entrega-04/Entrega-04.md](docs/entrega-04/Entrega-04.md). Os ajustes feitos a partir desses testes estão em [docs/entrega-05/alteracoes-pos-validacao.md](docs/entrega-05/alteracoes-pos-validacao.md).

---

## Histórico de Documentos das Entregas

- [Entrega 1 — Descoberta do Problema e da Oportunidade](docs/entrega-01/Entrega-01.md)
- [Entrega 2 — Validação do Problema, Clientes e Mercado](docs/entrega-02/Entrega-02.md)
- [Entrega 3 — Proposta de Valor, Modelo de Negócio e Definição do MVP](docs/entrega-03/Entrega-03.md)
- [Entrega 4 — MVP Funcional e Validação da Solução](docs/entrega-04/Entrega-04.md)
- [Entrega 5 — Alterações após a validação](docs/entrega-05/alteracoes-pos-validacao.md), [roteiro da demonstração](docs/entrega-05/roteiro-demo.md) e [dados guardados pelo sistema](docs/entrega-05/dados-armazenados.md)

---

## Situação Atual do Projeto

- **Concluído:** MVP funcional com os módulos de acesso, equipe, clientes, casos e processos, tarefas, prazos judiciais, documentos, agenda, painel, auditoria e administração; validação com 5 participantes; ajustes decididos na Entrega 4.
- **Em andamento:** relatório final, pitch e vídeo da Entrega 5.
- **Fora do MVP:** contagem automática de dias úteis, integração com tribunais, Google Calendar/Outlook, exportação da pauta semanal e hospedagem online.

## Organização do Repositório

- `docs/`: documentos de cada entrega, relatório final e apresentação.
- `src/`: código do backend e do frontend.
- `evidencias/`: capturas de tela por entrega.
- `testes/`: como rodar os testes automatizados e onde estão os testes com usuários.
- `prototipo/`: referência ao MVP funcional.

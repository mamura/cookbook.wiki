> Sistema para registrar, vesionar e compartilhar passos de resolução de chamados recorrentes entre membros do time de suporte N2

# Objetivo
Padronizar e acelerar resoluções recorrentes, reduzindo tempo médio de atendimento (TMA), variação entre analistas e retrabahlo. O sistema permite capturar o procedimento executado pelo analista, organizar em passos reutilizáveis e disponibilizar via busca rápida e integrações com a fila de chamados.

# Personas
- **Analista N2:** cria/edita tutoriais, anexa evidências, marca pré-requisitos e validações.
- **Lider/QA:** revisa, aprova e vesiona tutoriais críticos.
- **N1/N2 ampliado:** Consulta e executa tutoriais, registra feedback e sucesso/fracasso.

# Casos de uso (prioridade MVP)
1. Criar um tutorial a partir de um chamado (título, descrição breve, contexto, ambiente, impacto).
2. Registrar passos (lista ordenada), com tipo dos passos (CLI/SQL/UI/API), comandos e validações.
3. Marcar metadados (tags, produto/módulo, versões afetadas, sistemas, prioridades, tempo estimado).
4. Anexar evidências (prints, links, snippets de logs).
5. Busca full-text por título, tags, conteúdo dos passos e anexos (OCR opcional para imagens/pdf em roadmap).
6. Fluxo de aprovação simples: rascunho -> aprovado.
7. Controle de versão leve: histórico diffs (passos e metadados).
8. Execução essistida: modo leitura com checklist e registro de sucesso/erro.
9. Métricas: visualizações, taxa de sucesso, tempo médio de execução.

# Escopo do MVP
#### Deve ter
- CRUD de tutoriais e passos.
- Tags e associação a produtos/módulos.
- Status: draft | approved | archived.
- Versionamento simples (snapshot por publicação) e histórico.
- Busca (Scout + Meilisearch/Algolia ou Postgres full‑text para começar).
- Permissões básicas (role N2, QA, viewer). Policies por tutorial.
- Execução com checklist + registro de outcome.

#### Pode esperar (roadmap curto)
- Aprovação em dupla, SLA e RTO por tutorial.
- Modelos (templates) por tipo de incidente.
- Integração direta com a ferramenta de chamados (webhook + deep link).
- OCR de anexos, detecção de comandos perigosos (linting de passos).

# Modelagem de dados (ER leve)
**Entidade Principais**
- `users` (id, name, email, role: enum[N1,N2,QA,Admin])
- `tutorials` (id, title, summary, context, product_id?, module_id?, severity?, estimated_minutes, status, created_by, approved_by?, approved_at?, current_version_id?)
- `tutorial_versions` (id, tutorial_id, version, changelog, payload_json, published_by, published_at)
- `steps` (id, tutorial_id, pos, kind: enum[ui,cli,sql,api,other], title, body_md, command_text, validation_text, is_optional)
- `tags` (id, name, slug)
- `tutorial_tag` (tutorial_id, tag_id)
- `attachments` (id, tutorial_id, user_id, path, mime, label, size)
- `executions` (id, tutorial_id, user_id, ticket_ref, started_at, finished_at, outcome: enum[success,partial,failed], notes)
- `products` (id, name) / modules (id, product_id, name)

**Observações**
- `tutorial_versions.payload_json` guarda um snapshot (tutorial + steps + metadados) no publish.
- `steps` somente em rascunho; ao publicar, congelamos no snapshot da versão.
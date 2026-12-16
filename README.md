# RotaEco — Tech Project Canvas
> **Proposta de Valor (1 frase):** Conectamos empresas que precisam descartar eletrônicos a cooperativas locais, acionando a coleta inteligente assim que a rota atinge o volume mínimo viável.
> **Equipe:** [Gabriela Almeida, Gabriela Fança e Rogerio Francisco] | **Evento:** Ideathon FASUP

---

## Bloco 01 — O Problema (Dor Real no Dia a Dia)
- **Cenário atual:** Pequenas e médias empresas acumulam computadores, cabos, monitores e periféricos obsoletos por não possuírem volume individual suficiente para justificar o frete de empresas de reciclagem especializada. Por outro lado, cooperativas locais têm capacidade de triagem e reaproveitamento, mas perdem tempo e combustível em deslocamentos para buscar quantidades mínimas.
- **Quem sofre com isso:** Gestores de pequenas/médias empresas e escritórios (que ficam sem espaço físico e sem destinação ambientalmente correta) e trabalhadores de cooperativas locais de reciclagem (que perdem oportunidades de renda e matéria-prima).
- **Por que isso importa:** O acúmulo gera desperdício de espaço corporativo ou acaba levando ao descarte irregular de metais pesados no lixo comum, enquanto materiais valiosos deixam de gerar renda na economia circular local.

---

## Bloco 02 — A Solução (Nosso MVP & 2 Casos de Uso Principais)
- **Resumo da Solução:** Uma plataforma de logística reversa colaborativa que agrupa o registro de resíduos eletrônicos de empresas da mesma região. O sistema soma os volumes cadastrados e dispara automaticamente uma ordem de coleta para a cooperativa parceira apenas quando a rota atinge a carga mínima viável.
- **Caso de Uso 01 (Ação de Entrada):** A empresa cadastra um lote de eletrônicos para descarte informando categoria dos itens, volume/peso estimado e endereço/região de retirada.
- **Caso de Uso 02 (Ação de Saída/Consulta):** A cooperativa visualiza as rotas que atingiram 100% da meta de volume e confirma o agendamento da retirada do lote consolidado.

---

## Bloco 03 — Justificativa, Lógica & LGPD na Prática
- **Por que construímos assim:** Mantivemos o escopo focado na consolidação de demanda por região para eliminar o principal gargalo financeiro da logística reversa (o custo do transporte fracionado), exigindo apenas dados comerciais básicos de contato.
- **Regra de Decisão (`if / else`):** **SE** a soma do volume/peso dos lotes cadastrados na mesma rota for maior ou igual ao volume mínimo estabelecido → **aciona a cooperativa local e muda o status da rota para "Pronta para Retirada"**; **SENÃO** → **mantém o lote na fila de acúmulo com status "Aguardando Volume Mínimo"**.
- **Banco de Dados Mínimo (SQL):**
  - Tabela `Empresa`: `id`, `razao_social`, `regiao_rota`, `contato_responsavel` *(apenas dados corporativos/comerciais, sem CPF)*
  - Tabela `LoteEletronico`: `id`, `categoria_itens`, `peso_estimado`, `status_rota`, `id_empresa`
- **3 Pilares da LGPD aplicados:**
  1. **Minimização:** Coletamos apenas o nome e telefone/e-mail comercial do ponto focal responsável pela entrega dos equipamentos na empresa.
  2. **Consentimento:** Checkbox obrigatório no cadastro autorizando o compartilhamento do endereço e contato comercial exclusivamente com a cooperativa credenciada daquela rota.
  3. **Descarte:** Anonimização ou exclusão dos dados pessoais do ponto focal corporativo após a emissão do comprovante de coleta e destinação final.

---

## Bloco 04 — Validação do MVP (Excalidraw + Vitrine Funcional)
- **Laço de Repetição na Vitrine (`for / while`):** Para cada lote ou rota ativa salva na tabela `LoteEletronico`, o sistema percorre a lista e exibe um card com a barra de progresso do volume acumulado até completar todos os registros da região.
- **Evidências Visuais (Diagramas salvos na pasta `img/`):**
  - `01-casos-uso.png` — Tela principal e os 2 casos de uso centrais (Registro da Empresa e Aceite da Cooperativa)
  - `02-logica-if-else.png` — Fluxograma da regra de gatilho por volume mínimo da rota
  - `03-banco-dados.png` — Modelagem das tabelas mínimas (SQL)
  - `04-laco-repeticao.png` — Funcionamento da vitrine de rotas e barras de progresso
  - `05-lgpd.png` — Fluxo de consentimento comercial e descarte de dados pós-coleta
- **Link da Landing Page no ar (GitHub Pages):** [Cole aqui o link publicado pela equipe]

---

## Bloco 05 — Projeção & Próximos Passos
- **Fase 01 (Persistência Real):** Conectar a interface ao banco de dados SQL real com cálculo automático de soma de peso por bairro/região e painel de controle para as cooperativas.
- **Fase 02 (Automação):** Implementar disparos automáticos via WhatsApp/e-mail para avisar as empresas da rota assim que a meta for batida e gerar o Manifesto de Transporte de Resíduos (MTR) simplificado.
- **Impacto Esperado:** Redução de até 60% nos custos de deslocamento ocioso das cooperativas, aumento no reaproveitamento de componentes eletrônicos locais e rastreabilidade ambiental para as empresas participantes.

---

## Bloco 06 — Time & Papéis na Entrega
- **[Gabriela Almeida]** — GTI (1º Período) • *Ideação & Pitch (Porta-Voz)*
- **[Gabriela França]** — GTI (1º Período) • *LGPD, Regras & Documentação*
- **[Rogerio Francisco]** — ADS (3º Período) • *Banco de Dados, Lógica & Excalidraw*
- **[Gabriela Almeida]** — ADS (3º Período) • *Landing Page, Piloto de Tela & GitHub Pages*
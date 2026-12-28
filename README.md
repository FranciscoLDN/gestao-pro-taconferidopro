# Gestão Pro — Tá ConferidoPro (modelo base)

Sistema de gestão financeira para **empresas médias**. Preço de lançamento: **R$ 229–329/mês**, com **Analisar IA PRO completa incluída**
(limite mensal simples; na demonstração, IA é exemplo de modelo).

> **O que é este pacote:** modelo base demonstrável e funcional no navegador, com dados de
> exemplo realistas (Vale Verde Distribuidora), para apresentação a clientes/investidor e
> adaptação ao primeiro cliente. **Não é ainda o produto final em nuvem**: os dados ficam
> salvos no aparelho (localStorage), sem login real, sem sincronização entre aparelhos e sem
> cobrança de assinatura. A versão vendável reaproveita a base do ContemplaPro (login, nuvem
> Supabase, painel de controle das empresas, bloqueio por assinatura) com esta cara e estas telas.

## Telas

- **Início** — entrou / saiu / sobrou no mês, saldo em conta, a receber, a pagar,
  atrasadas e vencendo hoje em destaque, próximos vencimentos.
- **Contas** — a pagar e a receber com filtros (abertas, a receber, a pagar, atrasadas,
  baixadas), **dar baixa / desfazer baixa**, **✎ Editar e Excluir visíveis em cada cartão**
  (o mesmo formulário da nova conta, já preenchido; excluir pede confirmação explicando o
  efeito), atraso destacado em vermelho com dias de atraso, "ver detalhes" (categoria,
  vencimento, responsável) e botão **Cobrar no WhatsApp**. Conta baixada/conferida: editar
  avisa antes, e mudar valor/tipo desfaz a conferência com o extrato; excluir devolve a
  linha do banco para "Para conferir" (a linha do extrato não é apagada).
- **Fluxo de caixa** — saldo hoje, saldo previsto em 30 dias, gráfico semana a semana e
  previsão dia a dia com saldo acumulado. Cada linha do dia a dia tem **Editar/Excluir conta**
  (altera a conta de origem em Contas e a previsão recalcula).
- **Conciliação bancária** — mesmo padrão do ContemplaPro Caixa v2 (2026-12-18):
  extrato do banco de um lado, **Lançamentos do sistema** (contas baixadas) do outro,
  cartões compactos de uma linha com detalhe atrás de "Ver detalhes". Botão só
  **✓ Conferido** sempre visível quando há par sugerido (mesmo valor e sentido); ao
  conferir, o par sai dos pendentes e fica no histórico **Ver conferidos**, com
  **Desfazer conferência**. **Editar/Excluir dos dois lados** (item do extrato e conta
  do sistema; editar valor/tipo de item conferido desfaz a conferência com aviso).
  No topo, dois painéis **sempre abertos** (sem botão para abrir), título em negrito:
  **Lançamento Bancário** (origem: item do extrato ou manual a pagar/receber, com
  baixa opcional) e **Cadastro de bancos** (contas com saldo informado,
  editar/excluir e formulário de nova conta). Salvar limpa o formulário e ele
  continua aberto; Editar (lançamento ou banco) preenche o formulário aberto.
  Item sem par tem **+ Criar lançamento e conferir**. **Importar extrato OFX**: arquivo
  `.ofx` do banco lido no próprio aparelho (não sai dele), prévia selecionável,
  duplicados marcados e desmarcados (FITID ou data+valor+descrição), entra no banco
  selecionado e já recebe sugestão de par.
- **Relatórios** — relatório **do período** (Este mês, Mês passado, Últimos 30 dias ou
  Personalizado de/até): entrou, saiu, sobrou (com % do que entrou), quem está devendo
  (em aberto hoje, com parte atrasada), melhores clientes (recebido no período), para onde
  foi o dinheiro (pago no período, por categoria), resumo, **Contas do período**
  (vencimento ou baixa no período, com Editar/Excluir da conta de origem) e
  **Conciliação conferida no período** (itens do extrato já conferidos, pela data do
  extrato, com banco, conta ligada e totais). Exporta em **PDF (impressão)** — impressão
  limpa só do relatório, para "Salvar como PDF" — e **Excel (CSV)** — planilha CSV com
  `;` e decimal com vírgula, que abre no Excel com valores somáveis. Na Conciliação há o
  botão **Tirar relatório (PDF / Excel)** para tirar logo depois de conferir. São valores
  **calculados** das contas/extrato (não se editam no relatório): as linhas de resumo têm
  **Ver contas**, que abre Contas já filtrado na pessoa/categoria.
- **Equipe** — usuários e permissões simuladas (selo "exemplo simulado"), com "Ver como ele" /
  seletor **Entrar como** no topo para demonstrar cada visão. Não é cadastro nesta
  demonstração, então não há editar/excluir usuário aqui — a tela explica; na versão paga o
  dono cadastra, edita permissões e remove. Botão para restaurar os dados de exemplo.

## Regras do modelo

- **Cobrança organizada pelo WhatsApp**: o sistema prepara a mensagem com nome, valor e
  vencimento; o usuário confere e envia **um cliente por vez**. Nunca disparo em lote,
  nunca "automação" — é o envio assistido, dentro das regras do WhatsApp.
- **Permissões**: dono vê tudo; financeiro vê contas, fluxo e conciliação (sem relatórios
  do dono nem equipe); funcionário vê só as contas dele (sem caixa da empresa).
- **Baixa** registra a data de hoje e alimenta relatórios, fluxo e conciliação na hora.
  Desfazer baixa devolve a conta para abertas — e, se ela estava conferida com o extrato,
  avisa e desfaz a conferência junto.
- **Editar/excluir em todo lançamento cadastrado** (regra de 2026-12-18): cartão/linha de
  conta em Início, Contas, Fluxo e Conciliação tem Editar (formulário preenchido) e Excluir
  com confirmação explicando o efeito — na conciliação, dos dois lados (extrato e sistema)
  e também no cadastro de bancos. Registro derivado (relatório, previsão) não se edita
  direto: mostra a origem e leva à conta certa.
- **Datas de exemplo são relativas a hoje** (atrasadas, hoje, futuras), então a demonstração
  está sempre "viva", em qualquer dia que for apresentada.
- Essencial primeiro: detalhe atrás de "ver detalhes", nada duplicado, pouco texto.
- Celular em retrato (menu embaixo, botão + flutuante) e PC (menu lateral).
  **PWA instalável**: depois de publicado, "Adicionar à tela inicial" instala com ícone
  próprio e funciona offline após a primeira abertura.

## Como publicar (GitHub Desktop → Vercel)

Publicado em https://gestao-pro-taconferidopro.vercel.app (repositório
`gestao-pro-taconferidopro`). Para atualizar:

1. Copiar **o conteúdo** desta pasta (não a pasta) por cima do clone do repositório:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`.
2. No GitHub Desktop: Commit to `main` → **Push origin**. A Vercel publica sozinha.
3. Abrir o link no celular e conferir: Início, dar uma baixa, editar e excluir uma conta,
   cobrar no WhatsApp, importar um extrato OFX, conciliar um lançamento e tirar o
   relatório do período em PDF (impressão) e Excel (CSV).
   Publicar não é validar — testar no aparelho.

## Limitações honestas deste modelo

- Dados só no aparelho (localStorage): trocou de celular/computador sem a versão em nuvem, não leva junto.
- Login/permissões são simulados para demonstração (seletor "Entrar como"), sem senha real.
- Importação de extrato é só **OFX** (SGML dos bancos brasileiros e XML), lido no aparelho;
  PDF e CSV não entram. O extrato de exemplo continua na demonstração — importar um OFX real
  mistura os lançamentos reais com os de exemplo até a versão em nuvem/adaptação ao cliente.
  A sugestão de par casa pelo valor e sentido (conta baixada), não pela descrição.
- Sem nota fiscal, sem boleto/PIX integrado, sem cobrança automática da assinatura —
  entram depois, quando cliente pagante pedir.
- WhatsApp do cliente precisa estar cadastrado na conta para a cobrança abrir direto na conversa.
- Relatório: o PDF sai pela impressão do navegador ("Salvar como PDF"), não é arquivo
  gerado pelo sistema; o Excel é CSV com `;` (botão nomeado "Excel (CSV)"). Item conferido
  entra no período pela **data do extrato** (a demonstração não guarda a data em que a
  pessoa tocou em Conferido) e "quem está devendo" é a foto de hoje, não do período.

## Fase 1 de automações (v28) — fila "Decisões de hoje"
- Fila única no topo do Início, montada por regra e sem duplicar as antigas listas de atrasadas/vencendo hoje: cobrança priorizada (promessa vencida, dias de atraso e valor), conta a pagar atrasada/hoje, cobrança vencendo hoje e conciliação com par sugerido. Cada cartão com **Aprovar / Editar / Ignorar** (ignorar lembra amanhã; 5 essenciais, resto em "ver detalhes").
- **Aprovar nunca marca pago/recebido sozinho**: cobrança abre texto pronto editável (por idade da dívida, com chave Pix/assinatura da memória da empresa) para envio **manual, um a um** no WhatsApp, registrando **tentativa** e **promessa**; pagar/receber abre a conta **destacada** para a baixa manual que já existe; conciliação mostra o par e confere com um ok (a conta já estava baixada).
- Próxima ação escrita em cada cartão; atalhos diretos (Contas, Conciliação, Fluxo, + Nova conta); funcionário só vê as contas dele na fila, sem conciliação.
- **Memória da empresa** editável pelo dono/gerente em Equipe, transparente: chave Pix, assinatura e observações. A cobrança pronta já usa Pix/assinatura; no plano pago a Analisar IA PRO lê essa memória — não aprende sozinha nem guarda além do escrito.
- Data local corrigida (antes UTC podia virar o dia). Preço R$ 229–329/mês e Analisar IA PRO completa (600 análises/mês no plano pago; na demonstração, modelo) preservados. Sem promessa de backup. Cache `gestao-pro-v28-fase1-decisoes`.
- Teto da demonstração: dados só neste aparelho; fila e memória só rodam com o sistema aberto aqui.

## Correção auditoria 2026-12-24 (v29) — IA de modelo lê a tela
- A Analisar IA PRO de modelo não usa mais texto fixo: cada abertura/análise monta o snapshot dos dados de exemplo que estão na tela agora (contas vencidas/a vencer, clientes parados sem promessa futura, aguardando promessa, caixa até 7 dias incluindo vencidas, conciliação do extrato), nas mesmas definições do Início/Fluxo/Conciliação e no escopo de quem está usando (funcionário só as contas dele, sem caixa/conciliação da empresa).
- Editou, excluiu ou deu baixa numa conta, a resposta muda junto — inclusive pergunta livre sobre vencidas/a vencer/clientes parados/caixa/conciliação e a mensagem de cobrança sugerida (nome, valor, vencimento, Pix/assinatura da memória).
- Selo honesto de modelo permanece: é demonstração com dados de exemplo; no plano pago, a Analisar IA PRO completa (600 análises/mês) lê os dados reais da empresa. Preço R$ 229–329/mês preservado. Cache `gestao-pro-v29-ia-dados-da-tela`.

## Correção auditoria 2026-12-25 (v30) — IA não abre sozinha, sem duplicar
- Removido o pop-up de lembrete do primeiro acesso do dia (abria sozinho 600 ms após entrar, cobrindo a tela/botão) e o atalho de foto que abria a IA direto: a Analisar IA PRO de modelo só abre no clique do botão, nunca sozinha nem restaurada aberta.
- Análise deduplicada: um alerta por grupo (clientes parados, aguardando promessa, contas a pagar vencidas), essencial primeiro e a lista de nomes uma vez só atrás de "ver detalhes" — os mesmos clientes não se repetem como contas vencidas e clientes parados. Pergunta livre idem: lista única, cada cliente marcado parado/aguardando.
- IA de modelo continua lendo os dados de exemplo da tela (v29). Preço R$ 229–329/mês, Analisar IA PRO incluída (600 análises/mês no plano pago), gerente. Cache `gestao-pro-v30-ia-sem-abrir-sozinha`.

## Correção auditoria 2026-12-27 (v32) — IA conta a mesma fila de hoje
- Achado: fila Decisões de hoje com 9 itens (perfil limpo; 14 no perfil da auditoria com resíduos) e o modal da IA dizendo "0 alerta(s) agora", sem selo no botão. Causa: selo/modal contavam só lembretes criados pela pessoa, fonte paralela à fila.
- Correção: selo do botão, "Agentes de acompanhamento" e o resumo da IA derivam da MESMA `filaDecisoes()` do Início (contagem = itens da fila, respeitando o acesso: funcionário só os dele). O modal lista as pendências reais atrás de "ver as N pendência(s) da fila"; o resumo abre citando a fila e o alerta principal lista item a item em "ver detalhes", sem repetir nomes (parados/a pagar já estão na fila); aguardando promessa e ignoradas por hoje são ditas à parte. Lembrete de hoje aparece como "+N lembrete(s)" ao lado, sem entrar na contagem da fila. Pergunta livre com "fila/decisões" responde da mesma fonte.
- Bug achado no teste: conta criada pelo formulário nascia sem `tentativas` e derrubava a fila ao entrar nela (vencendo hoje/atrasada). Conta nova nasce completa e a fila tolera registro antigo sem o campo.
- Banner honesto da v31 preservado ("alterações ficam salvas só neste aparelho"), preço R$ 229–329/mês e Analisar IA PRO (600 análises/mês no plano pago) sem mudança. Cache `gestao-pro-v32-ia-mesma-fila-hoje`.

## Correção auditoria 2026-12-26 (v31) — banner honesto
- Banner da demonstração diz o que acontece de verdade: alterações salvas só neste aparelho, nada é enviado (antes só "só neste aparelho", sem dizer que salva). Sem mudança de função, preço R$ 229–329/mês e Analisar IA PRO (600 análises/mês no plano pago) preservados. Cache `gestao-pro-v31-banner-aparelho`.

## Correção 2026-12-28 (v33) — botão IA compacto, some com modal aberto
- Botão flutuante só "IA" (ícone + IA + selo), padrão ContemplaPro ativo, em todos os tamanhos; título do painel continua Analisar IA PRO e o selo segue contando a mesma fila Hoje.
- Com qualquer modal/form/sheet aberto (`.overlay.open`, painel/popup da IA, `dialog[open]`, `[aria-modal]` visível — MutationObserver), o botão recua (invisível, sem clique) e reaparece ao fechar; nunca cobre botões/texto.
- Cache `gestao-pro-v33-botao-ia-compacto`. Local, sem publicar; validação no aparelho pendente.

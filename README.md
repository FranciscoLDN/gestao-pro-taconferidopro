# Gestão Pro — Tá ConferidoPro (modelo base)

Sistema de gestão financeira para **empresas médias**. Preço de lançamento: **R$ 197–297/mês**.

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
  Lançamento único no botão azul **Lançamento Bancário** (origem: item do extrato ou
  manual a pagar/receber, com baixa opcional) e, abaixo, botão azul **Cadastro de
  bancos** no mesmo modelo (contas com saldo informado, editar/excluir, nova conta).
  Item sem par tem **+ Criar lançamento e conferir**. **Importar extrato OFX**: arquivo
  `.ofx` do banco lido no próprio aparelho (não sai dele), prévia selecionável,
  duplicados marcados e desmarcados (FITID ou data+valor+descrição), entra no banco
  selecionado e já recebe sugestão de par.
- **Relatórios** — entrou, saiu, sobrou (com % do que entrou), quem está devendo (com parte
  atrasada), melhores clientes, para onde foi o dinheiro (por categoria) e resumo do mês.
  São valores **calculados** das contas (não se editam no relatório): cada linha tem
  **Ver contas**, que abre Contas já filtrado na pessoa/categoria para editar/excluir o
  lançamento de origem.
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
   cobrar no WhatsApp, importar um extrato OFX e conciliar um lançamento.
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

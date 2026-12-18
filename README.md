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
  baixadas), **dar baixa / desfazer baixa**, atraso destacado em vermelho com dias de atraso,
  "ver detalhes" (categoria, vencimento, responsável) e botão **Cobrar no WhatsApp**.
- **Fluxo de caixa** — saldo hoje, saldo previsto em 30 dias, gráfico semana a semana e
  previsão dia a dia com saldo acumulado.
- **Conciliação bancária** — linhas do extrato casadas com as contas baixadas pelo valor;
  botão "Conferido, é essa" e progresso do mês conferido. **Importar extrato OFX**: o arquivo
  `.ofx` exportado do banco é lido no próprio aparelho (não sai dele), com prévia selecionável
  (data, descrição, valor, entrada/saída), duplicados marcados e desmarcados (mesmo FITID ou
  mesma data+valor+descrição) e sugestão de par com as contas baixadas logo após importar.
  O extrato de exemplo e a conferência manual continuam iguais.
- **Relatórios** — entrou, saiu, sobrou (com % do que entrou), quem está devendo (com parte
  atrasada), melhores clientes, para onde foi o dinheiro (por categoria) e resumo do mês.
- **Equipe** — usuários e permissões simuladas, com "Ver como ele" / seletor **Entrar como**
  no topo para demonstrar cada visão. Botão para restaurar os dados de exemplo.

## Regras do modelo

- **Cobrança organizada pelo WhatsApp**: o sistema prepara a mensagem com nome, valor e
  vencimento; o usuário confere e envia **um cliente por vez**. Nunca disparo em lote,
  nunca "automação" — é o envio assistido, dentro das regras do WhatsApp.
- **Permissões**: dono vê tudo; financeiro vê contas, fluxo e conciliação (sem relatórios
  do dono nem equipe); funcionário vê só as contas dele (sem caixa da empresa).
- **Baixa** registra a data de hoje e alimenta relatórios, fluxo e conciliação na hora.
  Desfazer baixa devolve a conta para abertas.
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
3. Abrir o link no celular e conferir: Início, dar uma baixa, cobrar no WhatsApp,
   importar um extrato OFX e conciliar um lançamento. Publicar não é validar — testar no aparelho.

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

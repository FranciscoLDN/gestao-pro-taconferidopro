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
  botão "Conferido, é essa" e progresso do mês conferido.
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

1. Criar um repositório novo no GitHub (ex.: `gestao-pro`) e clonar no computador.
2. Copiar **o conteúdo** desta pasta (não a pasta) para dentro do clone:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`.
3. No GitHub Desktop: Commit to `main` → **Push origin**.
4. Na Vercel: Add New Project → importar o repositório → Deploy (sem framework, sem build).
5. Abrir o link gerado no celular e conferir: Início, dar uma baixa, cobrar no WhatsApp,
   conciliar um lançamento. Publicar não é validar — testar no aparelho.

## Limitações honestas deste modelo

- Dados só no aparelho (localStorage): trocou de celular/computador sem a versão em nuvem, não leva junto.
- Login/permissões são simulados para demonstração (seletor "Entrar como"), sem senha real.
- Extrato bancário é de exemplo; importação de extrato real (OFX/CSV) entra na adaptação.
- Sem nota fiscal, sem boleto/PIX integrado, sem cobrança automática da assinatura —
  entram depois, quando cliente pagante pedir.
- WhatsApp do cliente precisa estar cadastrado na conta para a cobrança abrir direto na conversa.

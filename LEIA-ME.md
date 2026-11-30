# Finanças — como colocar no ar e instalar no iPhone

O app é só esta pasta: `index.html`, `manifest.webmanifest`, `sw.js` e ``. Não há servidor nem banco de dados; seus dados ficam no iPhone e, se você ativar, numa pasta oculta do app no seu Google Drive.

## 1. Publicar no GitHub Pages (uma vez, ~10 min)

1. Crie uma conta gratuita em github.com.
2. Clique em **New repository**, dê o nome `financas`, marque **Public** e crie.
3. Na página do repositório, clique em **uploading an existing file** e arraste **todo o conteúdo desta pasta** . Clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha `main` e `/ (root)` e salve.
5. Depois de 1–2 minutos, o endereço aparece no topo da página: `https://SEU-USUARIO.github.io/financas/`.

O código é público, mas **nenhum dado seu vai para o GitHub**: os lançamentos ficam só no aparelho e no seu Drive.

## 2. Instalar no iPhone

1. Abra o endereço no **Safari**.
2. Toque em **Compartilhar → Adicionar à Tela de Início**.
3. Abra pelo ícone. Toque em **Importar dados iniciais** e escolha `dados-iniciais.json` no Google Drive (app Arquivos → Drive → ARQUIVOS DRIVE).

## 3. Ligar o backup no Google Drive (uma vez, ~10 min)

1. Entre em console.cloud.google.com com sua conta Google e crie um projeto chamado `Financas`.
2. Em **APIs e serviços → Biblioteca**, ative a **Google Drive API**.
3. Em **Tela de consentimento OAuth**: tipo *Externo*, nome `Finanças`, seu e-mail; em *Usuários de teste* adicione seu próprio e-mail.
4. Em **Credenciais → Criar credenciais → ID do cliente OAuth**: tipo *Aplicativo da Web*; em *Origens JavaScript autorizadas* coloque `https://SEU-USUARIO.github.io`.
5. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`).
6. No app: **Mais → Google Drive e backup**, cole o ID, toque em **Salvar** e depois em **Sincronizar agora**.

O app pede só a permissão `drive.appdata`: ele enxerga apenas a própria pasta oculta, nunca seus outros arquivos. A cada sincronização guarda `dados.json` e um backup por dia (os últimos 30).

Importante: o iPhone pode apagar dados de apps web que ficam semanas sem uso. Por isso toque no ☁︎ de vez em quando, ou deixe o Drive ligado.

## 4. Atualizar o app

Suba os arquivos novos no mesmo repositório (substituindo os antigos) e troque a versão em `sw.js` (`financas-v1.0.0` → `financas-v1.0.1`). Seus dados não são afetados.

## O que tem na versão 1.0

- Cartões com fechamento, vencimento e limite (inclui parcelas futuras); fatura do mês; marcar como paga.
- Compras parceladas lançadas uma vez; assinaturas mensais; antecipação de parcelas com desconto; estorno com valor negativo.
- Divisão de qualquer gasto com outras pessoas; saldo de cada uma; pagamentos recebidos; cobrança pronta no WhatsApp.
- Fixos e boletos (com valor diferente num mês específico), receitas fixas, variáveis e sazonais, saldo das contas.
- Painel com sobra do mês, avisos de vencimento em 7 dias, previsão de 12 meses e gastos por categoria com limite.
- Exportação do mês e do ano em CSV (Excel/Sheets) e backup em .json.

Próximas versões (ver especificação): conferência com o CSV da fatura do Nubank, investimentos e metas, relatórios em PDF.

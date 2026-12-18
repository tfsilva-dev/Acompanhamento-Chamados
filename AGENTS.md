# Acompanhamento de Chamados

App web de acompanhamento de chamados (substitui planilha), com importação de dados históricos. Interface em PT-BR.

## Stack
- React + Vite (JavaScript), Tailwind, React Router, React Query, react-hook-form + zod, lucide-react.
- Supabase (`@supabase/supabase-js`) como banco e login. Importação/exportação de planilhas com `xlsx`.
- Deploy na Vercel (`vercel.json`). Lint com oxlint.

## Comandos
- `npm run dev`, `npm run build`, `npm run lint`.

## Banco
- Os arquivos `migracao_*.sql` e `rls_policies.sql` na raiz são aplicados à mão no Supabase. Não edite um já aplicado: crie outro.
- Toda tabela nova precisa de política RLS em `rls_policies.sql`.
- `revisar_apos_importacao_historica.txt` lista conferências pendentes da carga histórica.

## Regras
- Variáveis de ambiente ficam em `.env` (modelo em `.env.example`). Nunca commitar chaves nem dados reais de clientes.
- O código principal está concentrado em `src/App.jsx`; ao crescer, separe por tela em vez de aumentar o arquivo.

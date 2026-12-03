# My Finance 2.2

Atualização de continuidade da aplicação My Finance.

## Funcionalidades incluídas
- Menu Bento numa página própria e cabeçalho fixo.
- Objetivos financeiros: criar metas, indicar valor-alvo, valor reservado e prazo; acompanhar progresso; editar e apagar.
- Gastos extraordinários: escolher conta, valor, categoria, descrição e data; o gasto reduz o saldo real e o capital acumulado da conta. Editar/apagar repõe e recalcula os saldos.
- Não inclui despesas recorrentes nem registo de despesas quotidianas.

## Preservação dos dados
Mantém `localStorage` com a chave `myFinanceState` e IndexedDB `myFinanceDocuments`, para manter os dados existentes no mesmo endereço e navegador. Faça uma cópia de segurança antes da atualização. Não limpe os dados do navegador nem desinstale a PWA.

Os dados continuam locais neste dispositivo; esta versão não implementa sincronização cloud.

# My Finance 2.3

## Alterações
- A coluna Disponível e a coluna Acumulado mostram o mesmo saldo real por conta.
- O capital disponível no painel é a soma dos saldos reais das cinco contas.
- Nova contribuição mensal é apresentada separadamente como valor a distribuir, não como dinheiro já existente.
- Gastos extraordinários reduzem o saldo da conta e atualizam capital total, tabela e objetivos associados.
- Objetivos ligados a uma conta real: o progresso e o valor em falta são calculados automaticamente a partir do saldo dessa conta. Não existe campo manual para adicionar um valor fictício ao objetivo.
- Edição/apagamento de gastos reverte e reaplica os movimentos nos saldos.

## Preservação de dados
Mantém `localStorage` com a chave `myFinanceState` e IndexedDB `myFinanceDocuments`. Faça cópia de segurança antes de atualizar; mantenha o mesmo endereço da aplicação e não limpe os dados do navegador. A aplicação continua sem sincronização cloud automática.

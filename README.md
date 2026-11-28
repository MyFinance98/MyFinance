# My Finance 6.0

Aplicação PWA de gestão financeira familiar.

## Funcionalidades
- Distribuição automática do capital pelas cinco categorias (35%, 20%, 20%, 15%, 10%).
- Entradas extra adicionadas a qualquer momento e distribuídas imediatamente.
- Confirmação do valor do capital base com a tecla Enter.
- Registo de cada mês individualmente, com exportação PDF por mês.
- Eliminação individual de um mês, retirando o respetivo valor do acumulado e mantendo os outros meses.
- Arquivo local de documentos PDF e imagens através do IndexedDB.
- Dados financeiros guardados localmente no navegador.

## Publicar no GitHub Pages
1. Carregue os cinco ficheiros deste pacote para a raiz do repositório.
2. Em Settings > Pages, selecione Deploy from a branch, `main` e `/(root)`.
3. Abra o endereço HTTPS publicado.

## Nota sobre dados
Os dados financeiros e documentos ficam guardados localmente neste navegador/dispositivo. Não existe sincronização automática entre dispositivos. Não limpe os dados do navegador nem desinstale a aplicação sem antes confirmar que tem os dados de que precisa.


Versão 6.0 — inclui as abas ‘Distribuição integrada em Novas entradas’ (pré-visualização e confirmação de novo capital) e ‘As minhas contas’ (saldo atual, saldo ideal e diferença). As novas distribuições são acrescentadas aos saldos existentes sem substituir os valores anteriores.
- Menu Bento no canto superior esquerdo, com acesso às páginas e atalhos para histórico, relatórios e definições.


Versão 6.0: a pré-visualização da distribuição pelas cinco contas está integrada no formulário Novas entradas. A distribuição não pode ser confirmada separadamente; o único botão de confirmação regista o valor e atualiza os saldos uma única vez.

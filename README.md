# Controle de Despesas

Tela para lançar os gastos do mês no lugar da planilha. É um arquivo só (`index.html`), sem instalação e sem internet.

## Como usar

1. Abra `index.html` no navegador (Chrome, Edge ou Firefox).
2. Informe **quanto ganha por mês**. A renda do ano é calculada a partir dele.
3. Lance os gastos do mês (descrição, categoria, valor, data). Edite direto na tabela e marque o que já foi pago.
4. Use `‹` `›` no topo para trocar de mês, ou clique num mês no resumo do ano.
5. **Exportar para Excel** gera `despesas-<ano>.xlsx` com uma aba de resumo do ano e uma aba por mês com gastos.

## Recursos

- Gasto total do mês, saldo, % da renda e valor ainda a pagar.
- Renda diferente num mês específico (13º, férias, bônus) em "Renda deste mês".
- Botão para copiar os gastos do mês anterior (gastos fixos).
- Gastos por categoria.
- Resumo anual: renda, gastos e saldo de cada mês e do ano.
- Layout responsivo: celular (gastos em cartões), tablet, laptop e desktop.

## Onde ficam os dados

No quadro **Onde salvar**, escolha:

- **Neste aparelho:** os dados ficam só no navegador (localStorage). Eles somem se você limpar os dados do navegador, e não aparecem em outro navegador ou aparelho. Use **Backup** de vez em quando e **Restaurar** para carregar de volta.
- **Google Drive** (OneDrive em breve): a página faz login na sua conta, cria a pasta *Controle de Despesas* e salva lá o arquivo `dados.json`. Assim os dados aparecem em qualquer aparelho em que você entrar com a mesma conta. Antes de usar, configure os IDs de cliente: veja [CONFIGURAR-NUVEM.md](CONFIGURAR-NUVEM.md). A nuvem só funciona pelo GitHub Pages (https) ou por `localhost`.

O `.gitignore` deixa a pasta `backups/` e os arquivos `backup-despesas-*.json` fora do git, para seus dados financeiros não irem para o repositório.

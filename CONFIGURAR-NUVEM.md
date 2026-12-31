# Configurar Google Drive e OneDrive

Para a página fazer login no Google e na Microsoft, cada serviço precisa conhecer o app. Você registra o app uma vez em cada serviço e recebe um **ID de cliente**. Depois, coloca os IDs no `index.html`:

```js
const CONFIG_NUVEM = {
  googleClientId: 'COLE-AQUI.apps.googleusercontent.com',
  microsoftClientId: 'COLE-AQUI-O-ID-DO-APLICATIVO',
  microsoftTenant: 'common'
};
```

O ID de cliente **não é senha**: ele aparece para qualquer pessoa que abrir a página, e pode ir para o git. Nunca coloque no código um *client secret* (segredo do cliente). A página não precisa de um.

Configure só o serviço que for usar. A opção que ficar sem ID aparece em cinza na tela.

## Endereços usados

| Uso | Endereço |
|---|---|
| Site (GitHub Pages) | `https://lucasbalbino09.github.io/controle-de-gastos/` |
| Teste no computador | `http://localhost:8765/` |

O login **não funciona** com o `index.html` aberto direto do disco (`file://`). Para testar no computador, rode na pasta do projeto:

```bash
python3 -m http.server 8765
```

e abra `http://localhost:8765/`. Use `localhost`, não `127.0.0.1`, porque o endereço tem que ser igual ao cadastrado.

## Google Drive

1. Abra <https://console.cloud.google.com/> e crie um projeto (ex.: *Controle de Despesas*).
2. Em **APIs e serviços → Biblioteca**, procure **Google Drive API** e clique em **Ativar**.
3. Em **Google Auth Platform** (ou **Tela de consentimento OAuth**):
   - **Branding:** nome do app *Controle de Despesas* e seu e-mail de suporte.
   - **Público-alvo:** tipo **Externo**. Em **Usuários de teste**, adicione o seu Gmail (e de quem mais for usar).
   - **Acesso a dados:** adicione o escopo `.../auth/drive.file`.
4. Em **Clientes → Criar cliente**:
   - Tipo: **Aplicativo da Web**.
   - **Origens JavaScript autorizadas:** `https://lucasbalbino09.github.io` e `http://localhost:8765`.
   - Não precisa de URI de redirecionamento.
5. Copie o **ID do cliente** (termina em `.apps.googleusercontent.com`) para `googleClientId`.

Observações:
- O escopo `drive.file` só deixa a página ver os arquivos que ela mesma criou. O resto do seu Drive fica fora do alcance.
- Enquanto o app está em **Teste**, só os usuários de teste entram, e a tela de login avisa que o app não foi verificado. Para uso pessoal, isso basta.
- O acesso do Google dura 1 hora. Depois disso a página mostra **Conectar ao Google Drive**. Um clique e ela reconecta, normalmente sem pedir senha.

## OneDrive (em breve)

O OneDrive aparece na tela como **em breve** e está desligado. Para liberar: siga os passos abaixo, coloque o ID em `microsoftClientId`, apague a linha `emBreve: true` do objeto `ONEDRIVE` e tire o `disabled` do botão do OneDrive no `index.html`.


1. Abra <https://entra.microsoft.com/> (ou <https://portal.azure.com/>) e entre com sua conta Microsoft.
   Se pedir, crie a conta gratuita do Azure. O registro de app não tem custo.
2. Vá em **Aplicativos → Registros de aplicativo → Novo registro**:
   - **Nome:** *Controle de Despesas*. Esse nome vira a pasta `Aplicativos/Controle de Despesas` no seu OneDrive.
   - **Tipos de conta:** *Contas em qualquer diretório organizacional e contas pessoais da Microsoft*.
   - **URI de redirecionamento:** plataforma **Aplicativo de página única (SPA)**, endereço `https://lucasbalbino09.github.io/controle-de-gastos/`.
3. Depois de criar, em **Autenticação**, adicione outro URI SPA: `http://localhost:8765/`.
4. Em **Permissões de API → Adicionar uma permissão → Microsoft Graph → Permissões delegadas**, marque `Files.ReadWrite.AppFolder` e `offline_access`.
5. Na **Visão geral**, copie o **ID do aplicativo (cliente)** para `microsoftClientId`.

Observações:
- O escopo `Files.ReadWrite.AppFolder` só deixa a página ver a pasta própria do app. O resto do seu OneDrive fica fora do alcance.
- O login da Microsoft vale por até 24 horas. Depois disso, a página mostra **Conectar ao OneDrive** de novo.
- Os URIs de redirecionamento precisam ser **exatamente** os da tabela acima, com a barra no final.

## Como a sincronização funciona

- Cada alteração é salva no navegador na hora e enviada para a nuvem cerca de 1,5 segundo depois.
- Ao abrir a página, ou voltar para ela, a página confere se a nuvem tem uma versão mais nova e carrega essa versão.
- Se os dois aparelhos foram alterados antes de sincronizar, a página pergunta qual versão manter.
- Sem internet, tudo continua funcionando. As alterações vão para a nuvem quando a conexão voltar e você clicar em **Sincronizar agora** (ou reabrir a página).
- Ao voltar para **Neste aparelho**, a página para de sincronizar. Os dados continuam no navegador e na nuvem.

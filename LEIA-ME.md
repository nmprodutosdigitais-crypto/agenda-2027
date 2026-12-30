# Agenda Pessoal 2027 — publicação no GitHub Pages

Este pacote contém a página principal (`index.html`), manifesto PWA, ícones e service worker. O sistema pode ser publicado gratuitamente no GitHub Pages.

## 1. Criar o repositório
1. Entre em https://github.com e faça login.
2. Clique em **New repository**.
3. Nome sugerido: `agenda-2027`.
4. Selecione **Public** (GitHub Pages gratuito para repositórios públicos no plano gratuito).
5. Crie o repositório.

## 2. Enviar os arquivos
Na página do repositório, use **Add file → Upload files** e envie o conteúdo desta pasta, preservando a pasta `icons`:
- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `icons/icon-192.png`
- `icons/icon-512.png`

Finalize em **Commit changes**.

## 3. Ativar GitHub Pages
1. Abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`.
4. Clique em **Save**.
5. Aguarde a publicação. O endereço será semelhante a `https://SEU-USUARIO.github.io/agenda-2027/`.

## 4. Configurar Google Calendar OAuth
A integração Google já está preparada no HTML, mas exige configuração do proprietário:
1. Abra https://console.cloud.google.com/ e crie/selecione um projeto.
2. Ative **Google Calendar API**.
3. Configure a tela de consentimento OAuth e adicione as duas contas Google como usuários de teste, se o app estiver em modo de teste.
4. Crie um **OAuth Client ID** do tipo **Web application**.
5. Em **Authorized JavaScript origins**, adicione a origem do GitHub Pages, por exemplo `https://SEU-USUARIO.github.io` (sem caminho `/agenda-2027/`).
6. Copie o Client ID para o campo correspondente dentro da Agenda e conecte uma conta por vez, escolhendo os rótulos Pessoal e Profissional.

Não publique nem compartilhe Client Secret. Para este fluxo no navegador, use apenas o Client ID. Nunca coloque senhas ou segredos no repositório.

## 5. Instalar nos dispositivos Apple
- **iPhone/iPad:** abra o endereço publicado no Safari → Compartilhar → Adicionar à Tela de Início.
- **Mac:** abra o endereço no Safari ou Chrome; no Safari compatível, use Arquivo → Adicionar ao Dock. Também pode manter como favorito.
- Adicione cada conta Google ao app Calendário da Apple em Ajustes/Configurações → Calendário → Contas → Adicionar Conta → Google e ative Calendários.

## Observações importantes
- Os compromissos locais ficam no armazenamento do navegador; faça backups pelo botão da agenda. Eles não são automaticamente compartilhados entre aparelhos.
- Os eventos vinculados ao Google são enviados ao calendário principal da conta selecionada e podem aparecer no Apple Calendar após adicionar essa conta ao dispositivo.
- O token OAuth é mantido apenas na memória da sessão. Ao reabrir a página, pode ser necessário reconectar a conta antes de sincronizar ou editar eventos Google.
- A sincronização atual importa eventos de 2027 do calendário principal selecionado e envia ao Google os eventos locais vinculados quando salvos. Ela ainda não é uma sincronização contínua em segundo plano nem resolve conflitos simultâneos avançados.
- O service worker mantém o shell da aplicação disponível offline após a primeira visita; as chamadas Google exigem internet.

# Fila Barber (Firebase + Vercel)

Site estático (sem build). Login por e-mail/senha e dados em tempo real no Firebase.

## 1. Criar o projeto no Firebase (grátis)
1. https://console.firebase.google.com > **Adicionar projeto**.
2. **Criação > Authentication > Começar > E-mail/senha > Ativar**.
3. **Criação > Firestore Database > Criar banco** (modo produção, região mais próxima, ex.: southamerica-east1).
4. No Firestore, aba **Regras**: cole o conteúdo de `firestore.rules` e **Publicar**.
5. **Configurações do projeto (engrenagem) > Seus apps > ícone `</>` (Web)**: registre o app e copie o `firebaseConfig`.
6. Cole os valores em `firebase-config.js`.

## 2. Hospedar na Vercel
- Suba esta pasta para um repositório no GitHub e importe na Vercel (Framework: **Other**, sem build, sem comando), ou use `vercel --prod` na pasta.
- Depois do deploy, no Firebase: **Authentication > Configurações > Domínios autorizados > Adicionar** o domínio `seu-app.vercel.app`.

## Como funciona
- Barbeiro e cliente se cadastram com e-mail e senha e escolhem o papel no cadastro (não muda depois).
- Fila em tempo real via `onSnapshot`. Cada barbeiro tem sua fila; o cliente tem uma senha por vez.
- As regras (`firestore.rules`) garantem no servidor: só o barbeiro mexe na própria fila e serviços; o cliente só entra em fila aberta, com preço e duração iguais aos cadastrados, e só cancela a própria senha.

## Limites conhecidos
- Avisos (som, vibração, notificação) funcionam com a página aberta. Push com o celular bloqueado exige Firebase Cloud Messaging + Cloud Functions (plano Blaze).
- Qualquer usuário logado consegue ler as senhas da fila (necessário para calcular a posição de cada um). Só aparecem nome, serviço e horário de entrada.
- Para um produto comercial, vale mover chamar/concluir atendimento para Cloud Functions e adicionar App Check.

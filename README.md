# Escala de Comandante de Socorro · 3º GBM

Site estático (GitHub Pages) com Firebase (Authentication + Firestore).

## Configuração (uma vez)
1. `firebase-config.js`: cole o bloco `firebaseConfig` do console do Firebase.
2. Firebase Console > Authentication: ative **E-mail/senha** e crie o login do escalante.
3. Firebase Console > Authentication > Configurações > Domínios autorizados: adicione o domínio do GitHub Pages (ex.: `usuario.github.io`).
4. Firebase Console > Firestore > Regras: cole `firestore.rules`, trocando `EMAIL_DO_ESCALANTE` pelo e-mail do login do escalante, e publique.
5. Entre no site com o login do escalante. Em **Regras e datas > Importar dados**, envie o arquivo `.json` exportado da versão anterior (não fica neste repositório).

## Perfis
- **Escalante**: o primeiro login com o e-mail definido nas regras. Gera e publica a escala, homologa trocas, confirma afastamentos e cria o acesso dos oficiais (aba Oficiais).
- **Oficial**: recebe e-mail e senha provisória, troca a senha no primeiro acesso e confere os dados. Vê escalas publicadas, espelho e afastamentos; pede e aprova trocas; informa afastamentos com anexo; baixa PDFs.

Os dados ficam no Firestore, protegidos pelas regras. Este repositório guarda só o código.

## Livro de Partes (`partes/`)
App independente da escala, no mesmo site: `https://adriellyalmeida.github.io/escala-3gbm/partes/`.
1. No console do Firebase, cole o `firestore.rules` atualizado, trocando também `EMAIL_ADMIN_LIVRO` pelo e-mail de quem vai administrar o livro, e publique.
2. Entre em `/partes/` com esse e-mail (pode ser o mesmo login da escala). Esse primeiro acesso vira administrador.
3. Em **Militares**, crie o acesso dos adjuntos. Quem já tem login da escala entra com ele e clica em **Pedir acesso**.
4. Em **Configurações**, ajuste o cabeçalho do PDF, a hora da troca e os itens da parte.

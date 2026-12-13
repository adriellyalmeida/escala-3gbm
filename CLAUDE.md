# Escala de Comandante de Socorro · 3º GBM (CBMPA, Ananindeua)

Guia para o Claude trabalhar neste repositório. Responda em português.

## Arquitetura (decidida: manter)
- Site estático publicado pelo **GitHub Pages** a partir do ramo `main`, pasta raiz. Publicar = commit + push em `main`; o site atualiza em 1–2 minutos em https://adriellyalmeida.github.io/escala-3gbm/
- **Firebase** (projeto `escala-oficiais-3gbm`, plano gratuito): Authentication (e-mail/senha) e Firestore. Não usa Storage: anexos e assinatura ficam no Firestore como dataURL.
- Não há servidor próprio, build, framework nem `npm`. Tudo está em `index.html` (HTML + CSS + JS num arquivo só). Bibliotecas por CDN: Firebase compat 10.12.2 (gstatic), jsPDF 2.5.1 e SheetJS xlsx 0.18.5 (cdnjs).
- A segurança fica nas **regras do Firestore** (`firestore.rules`). O arquivo do repositório tem o marcador `EMAIL_DO_ESCALANTE`; o e-mail real só é colado no console do Firebase. **Nunca** coloque e-mail, nomes, MF ou dados da escala no repositório (ele é público).
- Ao mudar permissões, altere `firestore.rules` **e** avise a escalante para colar a nova versão no console (Firestore Database > Regras > Publicar), trocando o marcador pelo e-mail dela.

## Livro de Partes (app independente, pasta `partes/`)
- Endereço: https://adriellyalmeida.github.io/escala-3gbm/partes/ . Arquivo único `partes/index.html`, com `partes/firebase-config.js` próprio (hoje aponta para o mesmo projeto Firebase; para separar, basta trocar esse arquivo).
- **Não depende da escala dos oficiais**: usa só as coleções `partes_usuarios`, `partes_pedidos`, `partes_config/geral` e `partes_livros/{AAAA-MM-DD}`. Não ler nem gravar coleções da escala a partir dele.
- Perfis: `admin` (cria acessos, configura itens da parte, reabre e apaga livros), `adjunto` (abre e preenche o livro do seu serviço), `leitor` (só consulta). Quem preenche é o adjunto.
- O livro é aberto pelo adjunto, salvo automaticamente, e ao "Encerrar e assinar" fica travado; só o admin reabre. Cada livro guarda a lista de itens da época em que foi aberto.
- O serviço vai da hora da troca (`horaTroca`, padrão 08:00) até a mesma hora do dia seguinte; antes da hora da troca, o "serviço de hoje" é o de ontem.
- Regras em `firestore.rules` (bloco "Livro de Partes", marcador `EMAIL_ADMIN_LIVRO`).
- Próximas etapas previstas: mapas (viaturas: hora e hodômetro de saída; mapa da hora e ronda; ID das ocorrências), preenchidos pelo auxiliar mais antigo; depois memorandos. Unir tudo num app só fica para depois da aprovação.

## Arquivos
- `index.html`: o app da escala inteiro.
- `partes/`: o app do Livro de Partes.
- `firebase-config.js`: configuração pública do Firebase (não é segredo).
- `firestore.rules`: regras de segurança (cópia de referência).
- `manifest.webmanifest`, `img/`: ícones e brasões (usados também nos PDFs).

## Perfis (RBAC)
- `usuarios/{uid}`: `papel` = `escalante` ou `oficial`; `oficialId` liga a conta a um oficial; `trocarSenha` força a troca no 1º acesso.
- **Escalante**: tudo (gerar/publicar escala, oficiais, afastamentos, regras e datas, homologar trocas, criar acessos, importar/baixar banco).
- **Oficial**: vê escalas publicadas, espelho simplificado, afastamentos de todos; pede/aceita trocas; informa afastamento com anexo; baixa PDFs. Não vê contadores.

## Coleções do Firestore
`oficiais`, `afastamentos`, `escalas/{AAAA-MM}` (`dias`, `orig`, `manuais`, `subs`, `publicada`, `numero`, `obs`), `config/geral`, `config/assinaturaPub`, `trocas`, `pedidosAfast`, `anexos`, `usuarios`, `privado/{uid}`.

## Regras de negócio (não mudar sem a escalante pedir)
- Escala **preta** (dias úteis) e **vermelha** (sáb, dom, feriados nacionais, 15/08 e pontos facultativos cadastrados). Ponto facultativo só até 12h conta como **preta**.
- Escolha do dia: maior contador de dias sem servir naquela escala (contadores P e V independentes); a distribuição começa pela vermelha. Desempate: menos serviços no ano, depois o mais moderno.
- Folga mínima de 3 dias. 1 dia de apresentação após afastamento.
- **Escala corrida**: ligada por período pelo escalante; entra quem folga mais.
- Contagem começa em `config.inicioContagem` (01/12/2026); meses anteriores são histórico.
- Substituto ST/SGT (determinação do COP): nome livre no dia, fora dos contadores.
- **Trocas**: os dois militares aprovam, a escalante homologa. A homologação grava quem tira o serviço em `dias` e o escalado original em `orig`. **Toda contagem usa o original** (`servicos()`); telas de "quem está de serviço", calendário e PDF usam `executores()`. Autorização conta para o nomeado original; permuta não altera contadores. Aviso (sem bloquear) se quem cobre fica sem folga mínima ou afastado.

## Como testar antes de publicar
- Abra o site localmente em `http://localhost` (ex.: extensão Live Server do VS Code com host `localhost`). O login funciona porque `localhost` é domínio autorizado no Firebase.
- Atenção: o teste local usa o **banco real**. Para testar mudanças que gravam dados, prefira um usuário de teste e desfaça depois.
- Confira no console do navegador (F12) se não há erros, nas visões de escalante e de oficial.

## Commits
Mensagens curtas em português descrevendo a mudança. Publicar direto em `main` (é o que vai ao ar).

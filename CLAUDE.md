# Escala de Comandante de Socorro · 3º GBM (CBMPA, Ananindeua)

Guia para o Claude trabalhar neste repositório. Responda em português.

## Arquitetura (decidida: manter)
- Site estático publicado pelo **GitHub Pages** a partir do ramo `main`, pasta raiz. Publicar = commit + push em `main`; o site atualiza em 1–2 minutos em https://adriellyalmeida.github.io/escala-3gbm/
- **Firebase** (projeto `escala-oficiais-3gbm`, plano gratuito): Authentication (e-mail/senha) e Firestore. Não usa Storage: anexos e assinatura ficam no Firestore como dataURL.
- Não há servidor próprio, build, framework nem `npm`. Tudo está em `index.html` (HTML + CSS + JS num arquivo só). Bibliotecas por CDN: Firebase compat 10.12.2 (gstatic), jsPDF 2.5.1 e SheetJS xlsx 0.18.5 (cdnjs).
- A segurança fica nas **regras do Firestore** (`firestore.rules`). O arquivo do repositório tem o marcador `EMAIL_DO_ESCALANTE`; o e-mail real só é colado no console do Firebase. **Nunca** coloque e-mail, nomes, MF ou dados da escala no repositório (ele é público).
- Ao mudar permissões, altere `firestore.rules` **e** avise a escalante para colar a nova versão no console (Firestore Database > Regras > Publicar), trocando o marcador pelo e-mail dela.

## Arquivos
- `index.html`: o app inteiro.
- `firebase-config.js`: configuração pública do Firebase (não é segredo).
- `firestore.rules`: regras de segurança (cópia de referência).
- `manifest.webmanifest`, `img/`: ícones e brasões (usados também nos PDFs).
- `alteracoes/index.html`: app independente das **Alterações do Livro do Oficial** (coleções `alt_*`). Voluntários do ADM (`lancador`) lançam e corrigem as próprias alterações até o despacho; a administradora despacha, busca (por viatura, militar, período, situação) e emite cópia autêntica e memorando em PDF com numeração anual (`alt_config/contadores`). Nas regras, o marcador é `EMAIL_ADMIN_ALTERACOES`. Assinatura, endereço e destinatários ficam em `alt_config/geral`, nunca no repositório.

## Perfis (RBAC)
- `usuarios/{uid}`: `papel` = `escalante` ou `oficial`; `oficialId` liga a conta a um oficial; `trocarSenha` força a troca no 1º acesso.
- **Escalante**: tudo (gerar/publicar escala, oficiais, afastamentos, regras e datas, homologar trocas, criar acessos, importar/baixar banco).
- **Escalante temporário**: oficial com `usuarios/{uid}.temp = {ate (timestamp), ateStr, escala, afast, trocas, oficiais, regras}` gravado pela escalante (Regras e datas). Tem só as áreas marcadas até `ate`; não cria acessos, não nomeia outros, não importa dados, não usa a assinatura privada. No app: `P(area)`; nas regras: `tmp(area)`.
- **Oficial**: vê escalas publicadas, espelho simplificado, afastamentos de todos; pede/aceita trocas; informa afastamento com anexo; baixa PDFs. Não vê contadores.

## Coleções do Firestore
`oficiais`, `afastamentos`, `escalas/{AAAA-MM}` (`dias`, `orig`, `manuais`, `subs`, `publicada`, `numero`, `obs`), `config/geral`, `config/assinaturaPub`, `trocas`, `pedidosAfast`, `anexos`, `usuarios`, `privado/{uid}`.

## Regras de negócio (não mudar sem a escalante pedir)
- Escala **preta** (dias úteis) e **vermelha** (sáb, dom, feriados nacionais, 15/08 e pontos facultativos cadastrados). Ponto facultativo só até 12h conta como **preta**.
- Escolha do dia: maior contador de dias sem servir naquela escala (contadores P e V independentes); a distribuição começa pela vermelha. Desempate: menos serviços no ano, depois o mais moderno.
- Quem concorre: oficial ativo cujo posto está em `postosConcorrem`, ou com `oficiais.escala = "sim"` (reativado na escala); `escala = "nao"` tira da escala. Afastamentos de quem não concorre não aparecem na escala do mês (PDF, texto, planilha, gerador).
- Folga mínima de 3 dias. 1 dia de apresentação após afastamento.
- **Escala corrida**: ligada por período pelo escalante; entra quem folga mais (dias corridos desde o último serviço de qualquer tipo). Serviço tirado na corrida conta só para o contador do tipo do dia (P em dia útil, V em sáb/dom/feriado/ponto facultativo).
- Contadores P e V = quantidade de dias daquele tipo desde o último serviço naquele tipo.
- Contagem começa em `config.inicioContagem` (01/12/2026); meses anteriores são histórico.
- Substituto ST/SGT (determinação do COP): nome livre no dia, fora dos contadores.
- **Trocas**: os dois militares aprovam, a escalante homologa. A homologação grava quem tira o serviço em `dias` e o escalado original em `orig`. **Toda contagem usa o original** (`servicos()`); telas de "quem está de serviço", calendário e PDF usam `executores()`. Autorização conta para o nomeado original; permuta não altera contadores. Aviso (sem bloquear) se quem cobre fica sem folga mínima ou afastado.

## Como testar antes de publicar
- Abra o site localmente em `http://localhost` (ex.: extensão Live Server do VS Code com host `localhost`). O login funciona porque `localhost` é domínio autorizado no Firebase.
- Atenção: o teste local usa o **banco real**. Para testar mudanças que gravam dados, prefira um usuário de teste e desfaça depois.
- Confira no console do navegador (F12) se não há erros, nas visões de escalante e de oficial.

## Commits
Mensagens curtas em português descrevendo a mudança. Publicar direto em `main` (é o que vai ao ar).

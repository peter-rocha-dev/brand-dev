# T.E.A.C.R.M — Umbanda Esotérica

Sites de leitura da casa T.E.A.C.R.M (Umbanda Esotérica), em três versões
separadas — mesmo conteúdo doutrinário, cada uma com a sua identidade:

| Versão | Pasta | Tema |
|---|---|---|
| Original | `original/` | Fundo branco e claro, azul do convite nos detalhes |
| Oxóssi | `oxossi/` | Verde da mata, fixo — "Okê Arô" |
| Automática | `automatico/` | Muda de cor sozinha conforme o Orixá do mês |

A página inicial (`index.html`) é só um atalho para as três versões.

## Conteúdo

- Original: 47 seções numeradas, em ordem de aprendizado.
- Oxóssi: 52 seções numeradas, em ordem de aprendizado.
- Automática: 42 seções numeradas, em ordem de aprendizado.
- Tabelas: as sete linhas, as cores das velas, a leitura da chama,
  as ervas, as ervas de cada Orixá e o Orixá regente de cada mês.
- O cabeçalho mostra o selo do Orixá do mês e a fase atual da Lua,
  calculados pela data; na versão automática, as cores também mudam
  com o Orixá do mês (em dezembro: vermelho e dourado, Iansã e Oxum).

Todo o conteúdo vem dos Spaces da T.E.A.C.R.M no Muse, com base nos
livros de W. W. da Matta e Silva e em "Umbanda — A Proto-Síntese
Cósmica", de F. Rivas Neto. O que é tradição popular está separado e
marcado como tal em cada seção. Nenhum desenho de ponto riscado é
reproduzido no site.

## Hospedagem

- **Dev (teste):** projeto Cloudflare Pages `project-dev` — os três
  sites são publicados primeiro aqui, para testar no telefone.
- **Público:** projeto Cloudflare Pages `teacrm` — só depois de
  testado e aprovado no dev.
- Dev e público são separados, e tudo é separado da Adega Martins
  (site e servidor da loja não são tocados).

## Administração

A área de administração (gestão de conteúdo) **não** faz parte desta
versão pública: o site aqui é só de leitura. A edição continua nos
Spaces da T.E.A.C.R.M no Muse. Quando o conteúdo muda no Space, é
preciso exportar de novo (`getsite`), gerar as páginas
(`build.py`, em `~/workspace/teacrm-hosting/`) e publicar de novo.

## Transferência

Quando o Peter passar o site para o cliente, todos os arquivos deste
repositório são transferidos para ele. Nada foi transferido até aqui.


## Publicação de teste

Repositório sincronizado com o projeto Cloudflare Pages `project-dev`.
Nesta cópia de publicação, as imagens foram embutidas nos HTMLs (data URI)
para que o deploy automático a partir do Git funcione sem arquivos binários
separados. Os arquivos originais das imagens permanecem no pacote exportado.

NÃO ALTERAR. Este repositório só redireciona emburihotel.com.br para https://emburi.com.br. Não tem conteúdo do site e nunca deve ter. Nunca copiar páginas, textos, fotos, CSS ou JS do Emburi-Hotel para cá. Toda mudança no site é feita só no repositório Emburi-Hotel. Só mexer aqui se o Nicolas pedir mudança no próprio redirecionamento.

## O que tem aqui
- `CNAME`: emburihotel.com.br
- `index.html` e `404.html` (idênticos): mandam na hora para https://emburi.com.br com o mesmo
  caminho, a query string (UTMs, gclid, fbclid) e o #, por `location.replace`. Sem JavaScript, o
  meta refresh (dentro de `noscript`) e o link visível levam para a home. `noindex` e canonical
  apontando para https://emburi.com.br/.
- `_config.yml`: tira o `CLAUDE.md` do que o GitHub Pages publica.

O DNS de emburihotel.com.br não é mexido por aqui.

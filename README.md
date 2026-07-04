# word → fractal

Cada palavra é a semente de um fractal único e determinístico. Digite seu nome
e veja o fractal dele.

Site estático, sem dependências — tudo em um único [`index.html`](index.html),
com renderização via WebGL.

## Como funciona

- A palavra é normalizada (acentos e maiúsculas ignorados) e passa por um hash
  que alimenta um gerador pseudoaleatório — a mesma palavra sempre gera o mesmo
  fractal.
- O seed escolhe a família do fractal (Julia quadrático ou cúbico, Julia do
  Burning Ship, Julia do Tricorn, Phoenix), a constante `c` e a paleta de cores.
  Vários candidatos de `c` são avaliados na CPU e fica o primeiro
  suficientemente "interessante", para nenhuma palavra cair num fractal vazio.
- Palavras famosas geram os fractais clássicos: `mandelbrot`, `julia`,
  `burning ship`, `tricorn`, `phoenix`, `newton`.

## Uso

Abra o `index.html` no navegador (ou hospede no GitHub Pages).

- Arraste para mover, role/pince para dar zoom.
- `[ ▶ zoom automático ]` mergulha na borda do fractal e volta, em loop.
- O link `?w=palavra` abre direto no fractal daquela palavra.

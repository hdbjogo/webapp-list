# Webapp List

Lista dos web apps, com link para abrir cada um. Também é um PWA: dá para instalar (iPhone: Safari → Compartilhar → **Adicionar à Tela de Início**) e abre offline.

**Abrir:** https://hdbjogo.github.io/webapp-list/

Apps na lista: Scale Helper, QuadraJelly, Gemas do Ik, Sudoku do Ik, Labirinto do Ik, Travessia do Ik, CatWars e A Cidade Onde o Tempo Parou.

**Adicionar um app:** acrescente um item em `apps.js` (`path` é a pasta do app em hdbjogo.github.io; o ícone vem de `<path>/icon-192.png`) e mude `CACHE` em `sw.js`.

Arquivos: `index.html` (visual e montagem da lista), `apps.js` (a lista), `sw.js` (offline), `manifest.webmanifest` + ícones (`icon.svg` é a fonte).

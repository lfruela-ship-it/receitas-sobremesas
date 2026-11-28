# Receitas e Sobremesas

Caderno pessoal de receitas, sobretudo de sobremesas. É uma PWA de ficheiro único da **LF Design**, da mesma família que *Músicas e Acordes* e *Discos vinis*.

Funciona sem internet, instala-se no telemóvel como uma app e guarda tudo no próprio aparelho (IndexedDB), sem servidor nem conta.

## Funcionalidades

- **Biblioteca**: pesquisa por nome, ingrediente ou etiqueta, filtros por categoria e favoritas, ordenação.
- **Escalar a receita**: por porções, ou pela **forma** (redonda, quadrada ou retangular), proporcional à área. Arredonda as quantidades sozinha.
- **Temporizadores**: os tempos escritos nos passos ("20 min", "4 h") viram botões. Há som e vibração, e os temporizadores continuam depois de recarregar a app.
- **Modo cozinha**: um passo de cada vez em letra grande, com o ecrã sempre ligado e mudança de passo deslizando o dedo.
- **Lista de compras**: junta os ingredientes de várias receitas e soma os repetidos.
- **Colar receita**: separa sozinha título, ingredientes, passos, porções, temperatura e forma a partir de texto colado.
- **Também tem**: fotos (reduzidas automaticamente), registo de "Fiz hoje", duplicar receitas, partilhar e imprimir.
- **Cópia de segurança** em JSON, para exportar e importar.
- **20 receitas base** (portuguesas, suíças e clássicos).

## Publicar no GitHub Pages

1. Criar um repositório (por exemplo `receitas-sobremesas`) e enviar todos os ficheiros desta pasta.
2. Em **Settings → Pages → Build and deployment**, escolher *Deploy from a branch*, depois `main` / `(root)` → **Save**.
3. Esperar 1–2 minutos. A app fica em `https://<utilizador>.github.io/receitas-sobremesas/`.
4. No Android, abrir esse endereço no Chrome e tocar em **⋮ → Instalar app**.

## Atualizar

Depois de alterar o `index.html`, mude `VERSAO` no `sw.js` (por exemplo `receitas-v1.2`) e faça commit. Os telemóveis apanham a versão nova da próxima vez que abrirem a app com internet.

## Estrutura

```
index.html              app completa (HTML, CSS e JS)
sw.js                   service worker (funcionamento offline)
manifest.webmanifest    dados para instalar a app
icons/                  ícones da app e logótipo LF Design
.nojekyll               diz ao GitHub Pages para servir os ficheiros tal como estão
```

## Dados

Os dados ficam **só no aparelho**. Se limpar os dados do browser ou desinstalar a app, perde-os. Exporte em **Definições → Exportar ficheiro** com regularidade.

---

© LF Design · Luis Fruela

# Portfólio — Richard, Cientista de Dados

Site de página única (one-page), tema escuro editorial, em português. HTML/CSS puro, sem build — pronto para o **GitHub Pages**.

```
.
└── index.html   ← o site inteiro (auto-suficiente)
```

---

## 🚀 Como publicar no GitHub Pages

Repositório de destino: **`zheage/portfolio`** → o site ficará em **`https://zheage.github.io/portfolio/`**

### Pela interface do GitHub (mais simples)

1. Acesse https://github.com/zheage/portfolio
2. Clique em **Add file → Upload files** e arraste o `index.html` (e o `README.md`).
3. Escreva uma mensagem de commit (ex: "Portfólio de ciência de dados") e clique em **Commit changes**.
4. Vá em **Settings → Pages**.
5. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
6. Branch: **main** · pasta: **/ (root)** · clique em **Save**.
7. Aguarde ~1 minuto. O site estará no ar em **https://zheage.github.io/portfolio/**

### Via linha de comando (git)

```bash
# dentro da pasta com o index.html e README.md
git init
git add index.html README.md
git commit -m "Portfólio de ciência de dados"
git branch -M main
git remote add origin https://github.com/zheage/portfolio.git
git push -u origin main
```

Depois é só ativar o Pages em **Settings → Pages** (passos 4–7 acima).

> **URL limpa?** Se preferir o site na raiz (`https://zheage.github.io/`), use um repositório chamado `zheage.github.io` em vez de `portfolio`. O `index.html` funciona igual nos dois casos (usa caminhos relativos).

---

## ✏️ O que editar antes de publicar

O site já está completo visualmente; basta trocar os textos de placeholder por conteúdo real. Procure no `index.html` por trechos marcados com `[Edite]` / `[Empresa]` / `[Instituição]`:

| Onde | O que trocar |
|---|---|
| **Sobre** | Bio e os campos de "Foco / Experiência / Idiomas" |
| **Projetos** | Título, descrição, tags e links de cada projeto (3 cards) |
| **Stack** | Linguagens e ferramentas que você domina |
| **Experiência** | Cargos, empresas, datas e descrições |
| **Contato** | E-mail (`seu-email@exemplo.com`) e links de LinkedIn / GitHub / Kaggle / Currículo |

### Imagens dos projetos
Os projetos usam placeholders listrados. Para colocar prints reais:
1. Coloque as imagens numa pasta `img/` no repositório.
2. No `index.html`, substitua o bloco
   `<div class="ph"><span>...</span></div>`
   por `<img src="img/seu-print.png" alt="descrição" />`.

---

## 🎨 Detalhes de design

- **Tipografia:** Newsreader (serifa display) · Archivo (corpo) · JetBrains Mono (rótulos/dados) — via Google Fonts.
- **Tema:** carvão quente quase preto, texto creme, acento âmbar.
- **Acessível:** respeita `prefers-reduced-motion` e funciona sem JavaScript.

Para mudar a cor de acento, edite a variável `--accent` no topo do `<style>` em `index.html`.

# Portfólio — Hemerson Magalhães

Portfólio pessoal de **Hemerson Magalhães dos Santos**, desenvolvedor Full Stack com foco em Inteligência Artificial, de Uberlândia/MG.

Página única (landing page) em HTML, CSS e JavaScript, sem etapa de build: tema dark, verde-menta, partículas animadas em canvas, tipografia Inter + JetBrains Mono + Instrument Serif, cards translúcidos, estatísticas animadas e formulário de contato que monta a mensagem para WhatsApp ou e-mail.

## Estrutura

```text
portfolio-hemerson/
├── index.html   # página completa: HTML + CSS (<style>) + JS (<script>)
├── favicon.svg   # ícone da aba
├── og-image.png  # imagem da prévia ao compartilhar o link
├── README.md
└── .gitignore
```

As fontes são carregadas do Google Fonts (Inter, JetBrains Mono e Instrument Serif). Não há dependências de npm.

## Como rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```

## Como publicar

**GitHub Pages:** no repositório, vá em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`. O site fica em `https://magalhas-09.github.io/`.

**Vercel:** importe o repositório em vercel.com; como é um site estático, não precisa configurar build — a Vercel detecta o `index.html` automaticamente.

## Como editar

Tudo está no `index.html`:

- **Cores e tokens:** bloco `:root` no início do `<style>` (`--bg`, `--mint`, `--violet` etc.).
- **Textos e projetos:** procure pelo nome da seção ou do projeto (ex.: `BenKa`, `Especialidades`, `Experiência`).
- **Contatos:** procure por `wa.me`, `mailto:` e `linkedin.com`.
- **Animações:** partículas, contadores e entrada ao rolar estão no `<script>` no fim do arquivo.

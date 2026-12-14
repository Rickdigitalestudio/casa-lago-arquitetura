# 🏡 Casa Lago Arquitetura — Residências de lago em 3D 360°

<p align="center">
  <img src="https://rickdigitalestudio.github.io/profissional-rickdutra/img/casa-lago-arquitetura.svg" alt="Casa Lago Arquitetura — casas à beira do lago" width="820" />
</p>

<p align="center">
  <b>Diorama 3D interativo de casa de lago ao entardecer — arraste para girar 360°, role para explorar</b><br/>
  Estúdio de arquitetura · Residências de lago
</p>

<p align="center">
  <a href="https://rickdigitalestudio.github.io/casa-lago-arquitetura/">🌐 Site ao vivo</a> ·
  <a href="https://wa.me/5511989426415">📱 WhatsApp (11) 98942-6415</a> ·
  <a href="https://rickdigitalestudio.github.io/profissional-rickdutra/">🎨 Portfólio do Estúdio</a>
</p>

---

## 📖 Sobre

Site da **Casa Lago Arquitetura**, refeito em **13/12/2026** no padrão
**3D 360° com câmera guiada pelo scroll** do Estúdio Rick Digital: um diorama low-poly de
casa moderna de lago em corte (tipo casa de bonecas aberta) fica fixo atrás de toda a
página — dois volumes brancos horizontais, vidro piso-teto com sala, cozinha e suíte
mobiliadas e acesas, brises de madeira, deck com pergolado sobre a água, barco, árvores e
o brilho do sol no lago.

- **Arraste** para orbitar a casa em **360°** (com inércia; no celular, arraste horizontal
  gira e arraste vertical rola a página)
- **Role** e a câmera viaja entre os enquadramentos de cada seção, com suavização — nos
  materiais ela aproxima da fachada, no contato abre para o lago inteiro
- **Tour 3D** automático, hotspots numerados, pontinhos de navegação e barra de progresso

Tudo em **HTML + CSS + JavaScript** com **Three.js/WebGL**, sem build.

> ⚠️ As três casas são **projetos conceituais** do estúdio — estudos de arquitetura em
> render 3D, não obras construídas. O lago e as margens são o cenário do estudo.

## ✨ O que tem no site

- **Hero** — "Casas que nascem da paisagem, desenhadas no papel": 03 residências ·
  1.040 m² de área projetada · 100% vista para o lago
- **Portfólio — três casas, um lago**, com os renders originais:
  - **Casa Lago 01 — Espelho** (margem norte): dois volumes de concreto branco, vidro
    piso-teto nos dois pavimentos, laje sobre a água com reflexo ao entardecer ·
    420 m² · 4 suítes
  - **Casa Lago 02 — Pavilhão** (margem leste): pavilhão térreo horizontal, brises de
    madeira e deck de 18 metros · 310 m² · 3 suítes
  - **Casa Lago 03 — Península** (península sul): três pavimentos brancos, água em três
    lados, terraço com pergolado · 310 m² · 5 suítes
- **Processo "Do traço à chave"** em 4 etapas: estudo do terreno (semanas 1–2), conceito
  e prancha (3–5), render 3D realista (6–8) e obra acompanhada
- **Materiais** — concreto aparente, vidro piso-teto, madeira natural e pedra do próprio
  terreno, com as referências normativas (ABNT NBR 6118, 7190, 7199, 14698, 6122 e 15575)
- **Aplicativo do estúdio "em breve"** — prévia interativa da galeria de projetos,
  acompanhamento da obra e orçamento em um toque
- **O estúdio "Arquitetura sem pressa"** e contato direto no WhatsApp para quem tem um
  terreno perto da água
- Ângulo de câmera determinístico por seção, texto sempre legível sobre fundo escuro,
  fallback se o WebGL falhar e respeito à preferência de redução de movimento

## 🗂️ Estrutura

```
casa-lago-arquitetura/
├── index.html   # site 3D 360° completo (HTML + CSS + JS + Three.js, renders embutidos)
├── robots.txt
├── sitemap.xml
└── README.md
```

## 🚀 Rodando localmente

```bash
python -m http.server 8000
# depois abra http://localhost:8000
```

## 🌐 Deploy (GitHub Pages)

Publicado automaticamente pela branch `main` via **GitHub Pages**:

🔗 [`https://rickdigitalestudio.github.io/casa-lago-arquitetura/`](https://rickdigitalestudio.github.io/casa-lago-arquitetura/)

Também está no [portfólio do Estúdio Rick Digital](https://rickdigitalestudio.github.io/profissional-rickdutra/).

## 👨‍💻 Créditos

**Estúdio:** Estúdio Rick Digital — "Sites que Vendem"
**Design:** equipe de design do Estúdio Rick Digital — Laís Cunha Dantas e Leandra Farias
**Contato:** (11) 98942-6415

---

<p align="center">Casas que nascem da paisagem, desenhadas no papel. 🌅</p>

# 🎬 Clone Disney+ (projeto de estudo)

Reprodução da página de apresentação do Disney+, feita para praticar **SASS, Gulp e JavaScript** num layout comercial real: cabeçalho que aparece ao fazer scroll, separadores de atrações, planos, secções de imagem e texto, e perguntas frequentes em acordeão.

> 🎓 **Projeto académico:** trabalho feito no curso para aprender a reproduzir um layout comercial real. Não tem fins comerciais nem qualquer ligação à The Walt Disney Company; as marcas, logótipos e imagens pertencem aos respetivos donos. As fotografias de pessoas reais estão desfocadas nas capturas.

🔗 **Demo:** [clone-disneyplus-mauve-eta.vercel.app](https://clone-disneyplus-mauve-eta.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Gulp](https://img.shields.io/badge/Gulp-CF4647?style=flat&logo=gulp&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

---

## 📸 Página completa

<p align="center"><img src="screenshots/pagina-completa.jpg" width="600" alt="Página completa do clone"></p>

## 🔍 Detalhes

| Planos | Perguntas frequentes (acordeão) |
|---|---|
| ![Planos](screenshots/planos.jpg) | ![FAQ](screenshots/faq.jpg) |

## ✨ O que pratiquei

**SASS**
- Estilos organizados em **parciais** por secção (`_hero`, `_shows`, `_plans`, `_faq`, `_footer`…)
- **Variáveis** de cores e tipografia num ficheiro próprio (`_variaveis.scss`)
- Nomenclatura **BEM** (`shows__tabs__button--is-active`)
- **Media queries** para telemóvel, tablet e computador, com imagens diferentes para cada ecrã

**JavaScript (sem bibliotecas)**
- Cabeçalho que se **esconde no topo e aparece ao fazer scroll**, depois da secção principal
- **Separadores** para alternar entre listas de atrações (`data-tab-button` / `data-tab-id`)
- **Acordeão** nas perguntas frequentes

**Gulp (automatização)**
- Compilação e minificação do SASS
- Minificação do JavaScript com `uglify`
- Otimização de imagens com `imagemin`
- Tarefa `watch` para recompilar durante o desenvolvimento

## 📁 Estrutura

```
src/
├── images/    # Imagens originais
├── scripts/   # main.js
└── styles/    # main.scss e parciais por secção
gulpfile.js    # Tarefas de build (styles, scripts, images, watch)
index.html
```

## ▶️ Como executar

```bash
git clone https://github.com/hannasampaio/clone_disneyplus.git
cd clone_disneyplus
npm install
npm run build   # gera a pasta dist/
npm run dev     # recompila ao guardar
```

## 📚 Contexto

Projeto desenvolvido no âmbito da formação **Full Stack Java da EBAC** (módulos de SASS, Gulp e JavaScript), em 2023.

---

Desenvolvido por **Hanna Sampaio** · [LinkedIn](https://www.linkedin.com/in/hannasampaio7/) · [GitHub](https://github.com/hannasampaio)

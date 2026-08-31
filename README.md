# projeton

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog de Curiosidades Tech</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="header-container">
            <h1>Tech Blog</h1>
            <button id="btn-tema" class="btn-tema-escuro" aria-label="Alternar Tema">
                <span class="icon">🌓</span>
            </button>
        </div>
    </header>

    <main class="container">
        <section class="posts-grid">
            <article>
                <div class="article-icon">📦</div>
                <h2>O primeiro mouse não era de plástico</h2>
                <p class="author">Por: <strong>Giulliana Cestari</strong></p>
                <p class="content">
                    Antes do design ergonômico e das luzes RGB, o primeiro mouse do mundo foi construído em madeira! Criado por Douglas Engelbart em 1964, ele tinha o formato de uma caixa quadrada e apenas um botão.
                </p>
                <div class="article-footer">
                    <p class="source">Fonte: <a href="https://www.tecmundo.com.br" target="_blank" rel="noopener">TecMundo</a></p>
                    <div class="reactions">
                        <button class="like-btn">❤️ <span class="count">0</span></button>
                        <button class="like-btn">👍 <span class="count">0</span></button>
                    </div>
                </div>
            </article>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>/* --- Variáveis de Cores --- */
:root {
    --cor-fundo: #f4f7f6;
    --cor-texto: #2c3e50;
    --cor-card: #ffffff;
    --cor-primaria: #2980b9;
    --cor-secundaria: #87ceeb;
    --cor-botao-fundo: #34495e;
}

/* Modo Escuro */
.tema-escuro {
    --cor-fundo: #0f172a;
    --cor-texto: #f8fafc;
    --cor-card: #1e293b;
    --cor-primaria: #38bdf8;
    --cor-secundaria: #7dd3fc;
    --cor-botao-fundo: #334155;
}

/* [02:02] Transição suave aplicada a todos os elementos */
* {
    box-sizing: border-box;
    transition: background-color 0.3s ease, color 0.3s ease, box-shadow 0.3s ease;
}

body {
    margin: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: var(--cor-fundo);
    color: var(--cor-texto);
    line-height: 1.6;
}

.header-container {
    max-width: 900px;
    margin: 0 auto;
    padding: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.container {
    max-width: 900px;
    margin: 20px auto;
    padding: 0 20px;
}

.btn-tema-escuro {
    background-color: var(--cor-botao-fundo);
    border: none;
    width: 48px;
    height: 48px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 1.4rem;
    display: flex;
    align-items: center;
    justify-content: center;
}

/* [01:16] Cor do botão destacada no Modo Escuro */
.tema-escuro .btn-tema-escuro {
    background-color: var(--cor-secundaria);
}

.posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 25px;
}

/* [03:17] Adicionando Sombra (box-shadow) nos cards dos artigos */
article {
    background-color: var(--cor-card);
    padding: 25px;
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
}

.article-icon {
    font-size: 3rem;
    margin-bottom: 10px;
}

article h2 {
    color: var(--cor-primaria);
    margin-top: 0;
}

.author {
    font-size: 0.9rem;
    opacity: 0.8;
}

.article-footer {
    margin-top: auto;
    width: 100%;
}

.reactions {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 10px;
}

.like-btn {
    background: var(--cor-fundo);
    border: 1px solid rgba(0,0,0,0.1);
    padding: 6px 12px;
    border-radius: 6px;
    cursor: pointer;
    color: var(--cor-texto);
}// Alternar Tema Escuro / Claro
const btnTema = document.getElementById('btn-tema');

btnTema.addEventListener('click', () => {
    document.body.classList.toggle('tema-escuro');
});

// Contador de reações simples
document.querySelectorAll('.like-btn').forEach(button => {
    button.addEventListener('click', () => {
        const countSpan = button.querySelector('.count');
        let currentCount = parseInt(countSpan.textContent);
        countSpan.textContent = currentCount + 1;
    });
});# 🚀 Projeto Blog - Melhorias e Polimento Visual

Projeto de blog responsivo com suporte a tema claro/escuro e transições suaves.

## 📌 Ajustes e Melhorias Aplicadas

- [x] **Visibilidade do Botão de Tema:** Ajustada a cor de fundo do botão no tema escuro para dar contraste.
- [x] **Efeito de Transição:** Adicionada transição suave (`transition: background-color 0.3s ease`).
- [x] **Sombra nos Artigos:** Substituída a borda por `box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3)` para dar profundidade.
- [x] **Layout & Tipografia:** Melhora na legibilidade e espaçamentos das postagens.

## 🛠️ Tecnologias
- HTML5
- CSS3 (Variáveis CSS, Flexbox/Grid, Box-Shadow)
- JavaScript (DOM manipulation)

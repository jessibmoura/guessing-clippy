# Pergunte ao Clippy

Site simples de perguntas de sim ou não: você digita uma pergunta e recebe uma resposta aleatória ("sim", "não" ou "não tenho certeza", com variações).

## Arquivos

- `index.html`: o site inteiro (HTML, CSS e JavaScript)
- `clippy.png`: a imagem do personagem (adicione você mesmo; sem ela, aparece um 🔮)

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie `index.html` e `clippy.png` para a raiz.
2. Vá em **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Personalizar respostas

No `index.html`, edite as listas `sim`, `nao` e `talvez` dentro de `const respostas`.

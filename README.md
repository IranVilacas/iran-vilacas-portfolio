# Iran Vilacas — Portfólio

Site portfólio pessoal de **Iran Vilacas**, Analista de Desenvolvimento Jr. formado em Sistemas de Informação, feito para apresentar experiência, tecnologias e projetos a recrutadores de forma rápida e direta.

## Sobre o projeto

Site estático em **HTML, CSS e JavaScript puro**, sem dependências e sem etapa de build. O visual usa tema escuro elegante com acento verde/teal, layout responsivo, menu mobile, animações leves e respeito a `prefers-reduced-motion`.

### Seções

- Hero com nome, cargo, resumo, disponibilidade e links principais
- Sobre
- Tecnologias
- Experiência profissional
- Projetos em destaque com links para o GitHub
- Formação e idiomas
- Contato

### Projetos destacados

- [Inventory API — Spring Boot](https://github.com/IranVilacas/inventory-api-springboot)
- [Support Ticket System](https://github.com/IranVilacas/support-ticket-system)
- [Python Report Automation](https://github.com/IranVilacas/python-report-automation)
- [Kali Linux Tools Guide](https://github.com/IranVilacas/kali-linux-tools-guide)

## Tecnologias

- HTML5 semântico
- CSS moderno com variáveis, Grid e Flexbox
- JavaScript puro para menu mobile, ano automático e animação de entrada
- Metadados SEO/Open Graph
- Favicon SVG
- GitHub Actions para deploy no GitHub Pages

## Acessibilidade

- Link para pular ao conteúdo
- Landmarks e títulos hierárquicos
- Foco visível para navegação por teclado
- Contraste pensado para tema escuro
- Menu mobile com `aria-expanded` e `aria-controls`
- Animações desativadas/reduzidas com `prefers-reduced-motion`

## Como rodar localmente

Opção simples: abra o arquivo `index.html` no navegador.

Opção recomendada, com servidor local:

```bash
python3 -m http.server 8000
```

Depois acesse:

```text
http://localhost:8000
```

Também funciona com qualquer servidor estático, como a extensão Live Server do VS Code.

## Publicar no GitHub Pages

1. Crie um repositório público chamado `iran-vilacas-portfolio`.
2. Envie todos os arquivos deste projeto para a branch `main`.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **GitHub Actions** como fonte.
5. Faça push para `main` ou execute manualmente o workflow **Deploy GitHub Pages**.
6. O site ficará disponível em:

```text
https://iranvilacas.github.io/iran-vilacas-portfolio/
```

O workflow já está em `.github/workflows/pages.yml` e publica os arquivos estáticos da raiz do repositório.

## Estrutura

```text
iran-vilacas-portfolio/
├── .github/workflows/pages.yml
├── assets/favicon.svg
├── index.html
├── styles.css
├── script.js
├── README.md
├── GUIA-ENTREVISTA.md
└── .gitignore
```

## Contato

- LinkedIn: https://www.linkedin.com/in/iran-vilacas-0ba99320a/
- GitHub: https://github.com/IranVilacas
- E-mail: iranjuniorcr@gmail.com

---
<!-- marca-iran-vilacas -->
### ✦ Marca do autor

<p align="center"><img src="https://raw.githubusercontent.com/IranVilacas/IranVilacas/main/assets/marca-iran.jpg" alt="Marca de Iran Vilacas" width="420"></p>

**Iran Vilacas** — Analista de Desenvolvimento Jr. | Sistemas de Informação  
[GitHub](https://github.com/IranVilacas) · [LinkedIn](https://www.linkedin.com/in/iran-vilacas-0ba99320a/) · Rio das Ostras/RJ, Brasil

> Construído com curiosidade, código e persistência. — **Iran Vilacas**

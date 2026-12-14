# Guia de entrevista — site portfólio

## Como apresentar o projeto em 30 segundos

“Meu portfólio é um site estático em HTML, CSS e JavaScript puro, pensado para recrutadores encontrarem rápido meu resumo, tecnologias, experiência e projetos. Ele é responsivo, acessível, tem menu mobile, metadados de SEO/Open Graph e deploy automatizado no GitHub Pages com GitHub Actions. Escolhi não usar framework porque o site é institucional e simples; assim ele carrega rápido, não tem dependências e é fácil de manter.”

## Pontos técnicos para explicar

- **HTML semântico:** uso de `header`, `main`, `section`, `article`, `footer` e hierarquia de títulos para acessibilidade e SEO.
- **CSS responsivo:** variáveis de cor, Grid/Flexbox e media queries para celular, tablet e desktop.
- **JavaScript leve:** menu mobile com ARIA, ano automático no rodapé e animação de entrada com `IntersectionObserver`.
- **Acessibilidade:** link para pular ao conteúdo, foco visível, contraste no tema escuro e respeito a `prefers-reduced-motion`.
- **Deploy:** GitHub Actions publica os arquivos estáticos no GitHub Pages a cada push na branch `main`.

## Perguntas prováveis

### Por que não usou React?

Porque o portfólio não precisa de estado complexo nem rotas. HTML/CSS/JS puro reduz peso, dependências e manutenção. Eu uso React em projetos que precisam de interface dinâmica, como o sistema de chamados.

### Como você garante que funciona no celular?

O layout usa Grid/Flexbox e media queries. Em telas menores, as colunas viram uma só, os cards empilham e o menu vira botão hambúrguer acessível.

### O que você melhoraria depois?

Adicionar foto profissional, currículo em PDF para baixar, depoimentos se houver, analytics respeitando privacidade e talvez uma versão em inglês.

## Cuidados ao falar

- Não invente métricas de acesso ou resultados.
- Destaque que o conteúdo está alinhado ao currículo, LinkedIn e GitHub.
- Use o portfólio como mapa: cada card leva ao repositório com código, README e testes.

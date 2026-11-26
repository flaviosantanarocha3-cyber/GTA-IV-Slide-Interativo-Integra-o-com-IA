# GTA VI - Vice City | Slide Interativo

Aplicação web interativa inspirada no universo de **GTA VI** e na franquia **Grand Theft Auto**, com navegação entre personagens por carrossel/thumbnails, layout responsivo e geração de sprite estilizado a partir de foto enviada pelo usuário.


![alt text](image.png)
## Demonstração

- **Site online:** [https://gta-iv-slide-interativo-integracao.vercel.app/](https://gta-iv-slide-interativo-integracao.vercel.app/)

## Prévia do projeto

![Captura de tela do projeto GTA VI - Vice City](./assets/preview.png)

## Tecnologias e bibliotecas utilizadas

- **HTML5** (estrutura semântica, meta tags SEO, Open Graph e Twitter Card)
- **CSS3** (estilos modulares em `css/`, gradiente radial, animações, transições e media queries)
- **JavaScript (ES6+)** (`script.js` para controle do carrossel, navegação por botões/thumbnails, leitura de arquivo via `FileReader` e integração com IA)
- **Puter.js (`v2`)** (`puter.ai.txt2img` para transformar a foto enviada em sprite estilizado)
- **Google Fonts** (`Syne`, `Oswald`, `Inter` e `Archivo Narrow`)

## Funcionalidades

- **Carrossel de personagens:** navegação entre os slides (`Lucia`, `Jason`, `Franklin`, `Michael` e `Trevor`) usando os botões **Anterior** e **Próximo** ou clicando nas miniaturas no topo.
- **Destaque de slide ativo:** sincroniza a miniatura selecionada no menu com o slide visível na tela e aplica cores temáticas em títulos específicos.
- **Selfie estilizada com IA (`[Tirar Selfie]`):** permite selecionar uma imagem pelo input (`accept="image/*"`) e gera um sprite em estilo *cel-shaded* com fundo transparente, exibindo indicador de carregamento durante o processamento e substituindo o personagem principal no primeiro slide.
- **Layout responsivo:** adaptação de tamanhos de fontes, miniaturas, botões e personagens para telas de `1200px` até `480px`.

## Estrutura de pastas

```text
├── index.html
├── script.js
├── style.css
└── css/
    ├── geral.css
    ├── header.css
    ├── responsive.css
    └── section.css
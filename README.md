# Espaço Beleza Buritis

Site institucional de uma **clínica de estética fictícia** no bairro Buritis, em Belo Horizonte. O projeto foi feito com HTML, CSS e JavaScript puros, sem frameworks, em uma página única que reúne apresentação da clínica, catálogo de procedimentos com preços, localização, contatos, avaliações e botão de agendamento pelo WhatsApp.

🔗 **Demonstração:** https://danielfprocha.github.io/site-clinica/

> Todos os dados do site (nome, fundadora, endereço, telefones, preços, redes sociais e avaliações) são **fictícios** e servem apenas como demonstração.

## Funcionalidades

- **Navegação fixa** com links de âncora para cada seção da página
- **Seção "Sobre Nós"** com texto sobre a história da clínica, duas fotos do espaço e vídeo institucional incorporado (Vimeo)
- **Catálogo de procedimentos** com 8 cards, cada um com imagem, nome, descrição e preço: Limpeza de Pele, Peeling Químico, Microagulhamento, Radiofrequência Facial, Hydro Facial, Drenagem Linfática, Massagem Modeladora e Criolipólise
- **Localização** com mapa do Google Maps incorporado e horários de funcionamento
- **Contatos** com links para WhatsApp e e-mail, além de botão que **copia o telefone** para a área de transferência com feedback visual
- **Redes sociais** (Instagram, Facebook e TikTok)
- **Avaliações de clientes** em cartões, com nota geral e comentários
- **Botão flutuante do WhatsApp** e chamada no topo da página, com mensagem pré-preenchida
- **Layout responsivo**, adaptado de desktop a celular com media queries

## Otimização para buscadores (SEO)

- Título, `meta description` e tag `canonical`
- Tags **Open Graph** para pré-visualização em redes sociais
- Dados estruturados **JSON-LD** (`schema.org/BeautySalon`) com endereço, coordenadas, horários e lista de serviços
- `robots.txt` e `sitemap.xml`
- Verificação de propriedade do Google Search Console
- Imagens em **WebP**, com `loading="lazy"` e dimensões declaradas para evitar saltos de layout

## Tecnologias

- **HTML5** semântico
- **CSS3**, com variáveis (custom properties) para cores, fontes, sombras e bordas, Flexbox, Grid e media queries
- **JavaScript** (vanilla), para a função de copiar o telefone
- **Fontes:** Cormorant Garamond, Cormorant SC e DM Sans (Google Fonts) e Beauty Handwriting (fonte local em WOFF2)
- **Vimeo** (player) e **Google Maps** (embed)
- Hospedagem no **GitHub Pages**

## Estrutura do projeto

```
site-clinica/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── fonts/            # fonte Beauty Handwriting (WOFF2) e seu stylesheet
├── images/
│   ├── geral/        # logo, favicon, ícones, fotos da clínica e imagem de compartilhamento
│   └── servicos/     # imagens de cada procedimento
├── robots.txt
├── sitemap.xml
├── LICENSE
└── README.md
```

## Autor

**Daniel** ([@danielfprocha](https://github.com/danielfprocha))

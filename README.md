🌌 Star Wars - Catálogo de Filmes (A Saga Skywalker)

Uma aplicação web estática desenvolvida com HTML5 e CSS3 que apresenta um catálogo interativo em formato de tabela sobre a trilogia prequela de Star Wars e futuros lançamentos da franquia.

📋 Sobre o Projeto

Este projeto foi criado com o objetivo de praticar a estruturação semântica de dados tabulares em HTML, a incorporação de mídias externas e locais (imagens, vídeos do YouTube e arquivos de áudio), além da organização modular de folhas de estilo utilizando variáveis CSS (Design System).

✨ Funcionalidades

Exibição de Cartazes: Pôsteres oficiais de cada produção.

Sinopses Detalhadas: Resumos da trama de cada filme.

Trailers Integrados: Players de vídeo incorporados diretamente do YouTube (<iframe>).

Elenco Principal: Lista dos atores de destaque de cada obra.

Cronologia: Datas de lançamento e período em cartaz.

Acessibilidade / Áudio: Player de áudio nativo (<audio>) com a sinopse narrada para cada título.

🎬 Filmes Catalogados

Star Wars: Episódio I – A Ameaça Fantasma (1999)

Star Wars: Episódio II – Ataque dos Clones (2002)

Star Wars: Episódio III – A Vingança dos Sith (2005)

Próximos Lançamentos: Star Wars: Starfighter (Previsão: Maio de 2027)

🛠️ Tecnologias Utilizadas

HTML5: Estruturação semântica (<header>, <main>, <table>, <thead>, <tbody>, <iframe>, <audio>).

CSS3: Estilização modularizada com:

CSS Custom Properties (Variáveis): Padronização de cores e fontes.

Google Fonts: Utilização da fonte Anton para títulos de destaque.

Reset CSS: Padronização de margens e box-sizing entre diferentes navegadores.

📁 Estrutura de Pastas

├── index.html                  # Página principal com a estrutura da tabela
└── src/
    ├── audio/                  # Arquivos MP3 das sinopses narradas
    │   ├── sinopse-star-wars-EP01.mp3
    │   ├── sinopse-star-wars-EP02.mp3
    │   ├── sinopse-star-wars-EP03.mp3
    │   └── Sinopse-star-wars-starfighter.mp3
    ├── css/                    # Folhas de estilo modulares
    │   ├── design-system.css   # Variáveis de cores e importação de fontes
    │   ├── main.css            # Estilos principais da página e da tabela
    │   └── reset.css           # Reset de estilos padrão do navegador
    └── img/
        └── cartaz/             # Imagens dos pôsteres em formato .webp
            ├── star-wars__EP01.webp
            ├── star-wars__EP02.webp
            ├── star-wars__EP03.webp
            └── star-wars__StarFighter.webp


🚀 Como Executar o Projeto

Por se tratar de um projeto front-end estático, não há necessidade de instalar dependências ou configurar servidores complexos:

Faça o clone ou o download deste repositório.

Certifique-se de que as pastas de mídia (src/img e src/audio) estejam nos caminhos corretos.

Abra o arquivo index.html diretamente no seu navegador de preferência (Google Chrome, Firefox, Edge, etc.) ou utilize a extensão Live Server no VS Code.

💡 Sugestões de Melhorias Futuras

Corrigir pequenos detalhes de fechamento das tags <tbody> e </table> no HTML para garantir 100% de conformidade com a W3C.

Adicionar textos descritivos no atributo alt das imagens dos cartazes para melhorar a acessibilidade e o SEO.

Implementar responsividade (@media queries ou overflow-x: auto) para facilitar a visualização da tabela em dispositivos móveis.
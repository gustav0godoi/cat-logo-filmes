# 🎬 Catálogo de Filmes 2026

![HTML5](https://shields.io)
![CSS3](https://shields.io)
![Status](https://shields.io)

## 👨‍💻 Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em desenvolvimento web front-end no curso de **Desenvolvimento de Sistemas**. 

Meu objetivo aqui foi ir além de uma página estática simples: busquei construir uma interface estruturada para organizar dados complexos e elementos multimídia de forma limpa, responsiva e acessível, aplicando na prática os padrões exigidos no mercado.

---

## 📋 O que o Projeto Faz

A aplicação apresenta uma curadoria dos principais lançamentos cinematográficos de novembro e dezembro de 2026 (*Godzilla Minus Zero*, *Ebenezer e os Fantasmas do Natal*, *Jogos Vorazes: Amanhecer na Colheita* e *Vingadores: Doutor Destino*), reunindo em um só lugar:

* **Cartazes ilustrativos** e **sinopses completas**.
* **Elenco principal** organizado em listas estruturadas.
* **Trailers** incorporados para visualização direta na página.
* **Datas de estreia** e **período em cartaz**.
* **Player de áudio nativo** com a narração da sinopse de cada produção.

---

## 🛠️ Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3**

### Por que optei por HTML5 e CSS3 puros?
Decidi construir este projeto **sem depender de frameworks ou bibliotecas externas**. Acredito que dominar os fundamentos nativos da web é essencial antes de abstrair código com ferramentas avançadas. Essa escolha técnica garante:
1. **Domínio total da base:** Compreensão real de como o navegador renderiza tabelas, mídias e estilos.
2. **Performance e leveza:** Carregamento instantâneo, sem arquivos de terceiros desnecessários.
3. **Código limpo e manutenível:** Controle direto sobre a semântica e a estilização.

---

## ♿ Boas Práticas: HTML Semântico e Acessibilidade (`aria-label`)

Durante o desenvolvimento, priorizei a qualidade estrutural do código pensando tanto em motores de busca (SEO) quanto na experiência de usuários que dependem de tecnologias assistivas:

* **HTML Semântico:** Evitei o uso excessivo de `<div>` genéricas, empregando tags com significado real para o navegador — como cabeçalhos, seções temáticas, listas (`<ul>`, `<li>`), reprodutores nativos (`<audio>`) e tabelas estruturadas (`<table>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) usadas exclusivamente para dados tabulares.
* **Acessibilidade com `aria-label`:** Além de preencher os textos alternativos (`alt`) nas imagens dos cartazes, utilizei o atributo **`aria-label`** para dar contexto claro a leitores de tela. Isso permite que usuários com deficiência visual identifiquem facilmente a qual filme pertence cada player de narração em áudio e diferenciem as seções de *Filmes em destaque* e *Lançamento especial*.

---

## 📁 Estrutura de Pastas

```text
📦 catalogo-filmes-2026
 ┣ 📂 audios
 ┃ ┣ 📜 ebenezer.mp3
 ┃ ┣ 📜 godzilla.mp3
 ┃ ┣ 📜 jogos-vorazes.mp3
 ┃ ┗ 📜 vingadores.mp3
 ┣ 📜 index.html
 ┣ 📜 style.css
 ┗ 📜 README.md
```

---

## 🚀 Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd catalogo-filmes-2026
   ```

3. **Abra no navegador:**
   * Dê um duplo clique no arquivo `index.html`, ou
   * Abra a pasta no **VS Code**, clique com o botão direito em `index.html` e selecione **"Open with Live Server"**.

---

## 📬 Contato

Estou em busca de oportunidades para aplicar e expandir meus conhecimentos em desenvolvimento web. Vamos conversar!

* **LinkedIn:** [Seu Nome](https://linkedin.com)
* **GitHub:** [@seu-usuario](https://github.com)
* **E-mail:** seu.email@exemplo.com

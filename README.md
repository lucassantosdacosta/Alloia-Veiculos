# Redesign Alloia Veículos e Alloia Serviços

Projeto acadêmico de reformulação dos sites da **Alloia Veículos** (venda de seminovos e importados) e da **Alloia Serviços Automotivos** (oficina mecânica multimarcas), feito apenas com **HTML e CSS**.

> Projeto para fins acadêmicos, sem fins comerciais. Não tem vínculo oficial com a Alloia.

---

## Descrição

Os sites originais foram refeitos para ficarem mais profissionais, bonitos e atuais, mantendo a identidade da marca (dourado, marrom-escuro e bege, mais a logo da loja). O conteúdo (veículos, preços, textos, contatos e serviços) vem dos sites oficiais.

O projeto tem duas partes:

- **Alloia Veículos:** home, showroom com filtros, páginas de detalhe dos veículos, sobre e contato.
- **Alloia Serviços:** home, serviços, nossa história e contato. É um "site irmão" que usa a mesma paleta e as mesmas fontes, com visual de oficina técnica.

## Objetivos

- Aplicar conceitos de **UI/UX** (hierarquia visual, consistência, navegação clara, chamadas para ação).
- Construir layouts **responsivos**, que funcionam de celular a desktop.
- Usar **apenas HTML e CSS**, sem JavaScript e sem frameworks.
- Aplicar **boas práticas de acessibilidade** (HTML semântico, foco visível, contraste, textos alternativos).
- Organizar o conteúdo de forma completa: todos os links, especificações dos carros e ordenação por preço.

## Conteúdo abordado

- Estrutura semântica de páginas (`header`, `nav`, `main`, `section`, `article`, `footer`).
- Sistema de design com **variáveis CSS** (cores, fontes, raios e sombras).
- Layout com **Flexbox** e **CSS Grid**.
- **Design responsivo** com `media queries` e unidades relativas.
- Componentes feitos só com CSS:
  - menu "hambúrguer" (checkbox + `:checked`);
  - filtros do showroom (radio + `:has()`);
  - carrossel de fotos com setas (radio + `:checked` + `transform`).
- Páginas de detalhe com ficha técnica, equipamentos e galeria de fotos.
- Ordenação dos veículos do menor para o maior preço.
- Acessibilidade: link "pular para o conteúdo", `aria-label`, foco visível e `prefers-reduced-motion`.
- Integração com WhatsApp por link, com mensagem já preenchida por veículo.

## Tecnologias abordadas

| Tecnologia | Uso |
|---|---|
| HTML5 | Estrutura e semântica das páginas |
| CSS3 | Estilo, layout, animações e componentes |
| Google Fonts | Barlow, Barlow Condensed e IBM Plex Mono (esta só na Alloia Serviços) |
| WhatsApp (link `api.whatsapp.com`) | Contato rápido, sem backend |
| Visual Studio Code | Edição do código |

Paleta de cores (extraída do site e da logo):

| Cor | Código |
|---|---|
| Dourado | `#C1A15F` |
| Dourado escuro | `#9C7C36` |
| Marrom-escuro | `#1C1812` |
| Preto | `#14110D` |
| Bege | `#EBE8D5` |
| Bege dos destaques | `#D1C19C` |

## Estrutura do projeto

```
alloia-veiculos/
├── index.html                 # Home
├── showroom.html              # Lista de todos os veículos (filtros + ordem por preço)
├── sobre.html                 # Sobre a Alloia Veículos
├── contato.html               # Contato, endereço e formulário
├── veiculo-*.html             # Uma página por veículo (48 arquivos)
├── modelo-veiculo.html        # Modelo comentado para criar novas páginas de veículo
├── style.css                  # Estilos de todo o site da Alloia Veículos
├── logo.png                   # Logo da Alloia Veículos
├── README.md
└── alloia-servicos/
    ├── index.html             # Home da Alloia Serviços
    ├── servicos.html          # Serviços e marcas atendidas
    ├── sobre.html             # Nossa história
    ├── contato.html           # Localização, horário e WhatsApp
    └── style.css              # Estilos da Alloia Serviços
```

## Descrição das pastas

- **Raiz do projeto:** site da Alloia Veículos. Todas as páginas ficam na mesma pasta e compartilham o `style.css` e a `logo.png`.
- **`alloia-servicos/`:** site da Alloia Serviços, independente do outro, com `style.css` próprio.
- **Páginas `veiculo-*.html`:** uma por carro. O nome do arquivo segue o padrão `veiculo-marca-modelo-ano-km.html`.

> Fotos dos veículos, fotos da estrutura e a logo da Alloia Serviços são carregadas direto dos sites oficiais. Por isso, as imagens precisam de internet para aparecer.

## Como executar

Não precisa instalar nada.

1. Baixe ou clone a pasta do projeto.
2. Abra o arquivo `index.html` no navegador (clique duas vezes ou use "Abrir com").
3. Para o site da Alloia Serviços, abra `alloia-servicos/index.html`.

Opcional, no VS Code: instale a extensão **Live Server**, clique com o botão direito no `index.html` e escolha **Open with Live Server**.

Requisitos:

- Navegador atual (Chrome, Edge, Firefox ou Safari). Os filtros do showroom usam `:has()`, que precisa de uma versão recente.
- Conexão com a internet para carregar fontes e imagens.

## Estado atual e limitações

- Todas as 48 páginas de veículos existem, com nome, ano, km, preço e foto.
- Os veículos em destaque na home e mais alguns têm a página completa (carrossel com todas as fotos, ficha técnica e equipamentos reais do anúncio). Nos demais, a ficha mostra só o que o título do anúncio informa.
- Para completar um veículo, use o `modelo-veiculo.html` como base.
- O formulário de contato da Alloia Veículos abre o aplicativo de e-mail do usuário, porque o projeto não tem servidor.
- O estoque muda com frequência: veículos vendidos no site oficial podem continuar listados aqui.

## Referências

- Site oficial da Alloia Veículos: <https://alloiaveiculos.com.br/>
- Site oficial da Alloia Serviços: <https://alloiaservicos.com.br/>
- MDN Web Docs (HTML, CSS, acessibilidade): <https://developer.mozilla.org/pt-BR/>
- Google Fonts: <https://fonts.google.com/>
- WCAG 2.1, diretrizes de acessibilidade: <https://www.w3.org/TR/WCAG21/>

## Licença

Este é um projeto **acadêmico e sem fins comerciais**.

- O código do redesign (HTML e CSS) pode ser estudado e reutilizado para fins educacionais, com crédito ao autor. *(Se a escola ou o professor pedir uma licença específica, como MIT, troque este trecho.)*
- A **marca, a logo, os textos, as fotos, os preços e os dados dos veículos** pertencem à Alloia Veículos e à Alloia Serviços Automotivos. Não são cobertos por esta licença.

## Autor

- **Nome:** Lucas Santos da Costa
- **Curso/Turma:** Técnico em Desenvolvimento de Sistemas - t1dev-t4
- **Instituição:** Senai Mauá
- **Ano:** 2026

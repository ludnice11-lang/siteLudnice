<!-- README.md: é a "capa" do repositório. O GitHub mostra este arquivo logo abaixo da lista de arquivos.
     Ele usa Markdown: "#" faz títulos, "**texto**" faz negrito, "- " faz listas.
     Estes comentários (como este bloco) não aparecem no GitHub, servem só para si. -->

# Ludnice · Criação de Sites

Site profissional da **Ludnice**, que cria sites para pequenos negócios e projetos pessoais em **Portugal** e no **Brasil**.

<!-- Imagem de prévia do site. O caminho "previa.jpg" é o arquivo que já está na pasta -->
![Prévia do site da Ludnice](previa.jpg)

---

## Sobre o projeto

Este site é a montra do meu trabalho. Nele, quem precisa de um site pode:

- conhecer os **serviços** que ofereço;
- ver **como funciona** o processo, do primeiro contacto até ao site no ar;
- consultar os **preços** em euros (Portugal) ou em reais (Brasil);
- perceber os **prazos** que dependem de outras empresas (domínio, alojamento, Google);
- ver **trabalhos que já fiz**, com código QR para abrir no telemóvel;
- pedir um **orçamento** que segue já pronto para o WhatsApp.

## Serviços

| Serviço | O que é |
|---|---|
| **Site institucional** | Várias páginas para apresentar uma empresa: quem é, o que faz e onde a encontrar. |
| **Landing page** | Uma página única, pensada para levar o cliente a agir: entrar em contacto ou comprar. |
| **PWA (Aplicação Web Progressiva)** | Um site que se instala no telemóvel como uma app, sem depender das lojas de apps. |
| **Manutenção** | Atualização de textos, fotos e preços sempre que for necessário. |
| **Perfil no Google** | Configuração do perfil do negócio para aparecer nas pesquisas e no Google Maps. |

## Funcionalidades do site

- **Design responsivo:** adapta-se ao telemóvel, ao tablet e ao computador.
- **Menu para telemóvel:** abre e fecha com um toque.
- **Cartões de serviço:** mostram mais detalhes ao clicar.
- **Preços por país:** alternância entre valores em euros e em reais.
- **Formulário de orçamento:** prepara a mensagem e abre o WhatsApp.
- **Animações suaves:** as secções surgem à medida que a página é percorrida.
- **Botão "voltar ao início":** aparece apenas depois de rolar a página.
- **Prévia ao partilhar:** título, descrição e imagem próprios no WhatsApp e no Facebook.

## Mostruário

Projetos que aparecem no site:

- **[Bebê Livre](https://ludnice11-lang.github.io/site-bebe-livre/)**: site informativo sobre o desenvolvimento de bebés dos 0 aos 3 anos, inspirado na abordagem Pikler.
- **[App de marcações (demo)](https://apptreinodemo.web.app/)**: PWA para marcação de aulas e serviços, que se instala no telemóvel.

## Tecnologias

Feito à mão, sem bibliotecas nem frameworks:

- **HTML**: a estrutura e o conteúdo das páginas.
- **CSS**: as cores, os tamanhos e o visual.
- **JavaScript**: as partes que reagem ao clique (menu, cartões, preços, formulário).

## Estrutura dos arquivos

```
├── index.html         → página principal
├── privacidade.html   → política de privacidade
├── style.css          → estilos (visual do site)
├── script.js          → interações (menu, preços, WhatsApp...)
├── favicon.svg        → ícone da aba do navegador
├── previa.jpg         → imagem da prévia ao partilhar o link
├── qrcode-*.png       → códigos QR do mostruário
├── fontes/            → tipos de letra do site
└── imagens/           → fotos dos cartões e do fundo
```

## Como ver o site no seu computador

1. Faça o download do repositório (botão verde **Code → Download ZIP**) ou clone-o:
   ```
   git clone https://github.com/ludnice11-lang/siteLudnice.git
   ```
2. Abra a pasta no **VS Code**.
3. Clique com o botão direito em `index.html` e escolha **Open with Live Server**.
   (Ou, simplesmente, abra o `index.html` com dois cliques no navegador.)

---

© Ludnice · Criação de Sites

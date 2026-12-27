# template-plataforma-0001 · Arco

Template de site da plataforma (00047) para **um sistema online**, com o
[@ocahub/kit](https://www.npmjs.com/package/@ocahub/kit): abertura com o celular saindo do
arco, recursos com telas ilustrativas, como funciona, contratação, contato e blog.

![Capa](preview.png)

## Seções (`template.json`)

| Tipo | O que é |
|---|---|
| `header`, `footer` | Faixa, marca, menu e botão; chamada final, links, contatos e linha legal |
| `hero` | Texto e a ilustração (recorte **sem fundo**) saindo do arco, com o celular na frente |
| `pagehead` | Topo das páginas internas, com atalhos (`Texto \| #âncora`) |
| `showcase` | Três recursos com foto e cartão, mais uma linha de textos curtos |
| `steps` | Etapas em arcos |
| `feature` | Um recurso em detalhe, ao lado de uma tela ilustrativa (`Mock.vue`) ou foto |
| `columns`, `network`, `faq`, `text`, `document` | Colunas, destaque com foto, perguntas, texto e contrato publicado |
| `posts` | Últimas do blog (some quando não há post) |
| `plans` | Os planos do módulo, lidos da plataforma ao abrir a página |
| `signup` | Contratação: plano, dados, contrato e pagamento da adesão |
| `contact` | Canais e o formulário que abre o WhatsApp ou o e-mail |

`plans` e `signup` leem a API pública do core: o endereço do site precisa estar em
`SITE_ALLOWED_ORIGINS`. Sem plano publicado, mostram um texto e o botão do WhatsApp.

## Desenvolvimento

    npm ci && npm run dev   # http://localhost:3033, com o conteúdo padrão

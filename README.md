# Catálogo no WhatsApp

Site de catálogo, cardápio ou agenda para negócios de bairro, com o **pedido enviado direto pelo WhatsApp**.
Não tem mensalidade nem comissão, e fica pronto em 24 horas.

🔗 **Site no ar:** https://davihonoriodev.github.io/catalogo-whatsapp/

| Demonstração | Para quem | Link |
|---|---|---|
| Loja de roupas | lojas, boutiques, moda praia | [demo-loja](https://davihonoriodev.github.io/catalogo-whatsapp/demo-loja/) |
| Lanchonete | lanches, açaí, marmitas | [demo-lanchonete](https://davihonoriodev.github.io/catalogo-whatsapp/demo-lanchonete/) |
| Barbearia | salões, barbearias, serviços com horário | [demo-barbearia](https://davihonoriodev.github.io/catalogo-whatsapp/demo-barbearia/) |

> Os negócios das demonstrações são fictícios.

---

## Para que serve

Muitos negócios pequenos vendem pelo Instagram e pelo WhatsApp, mas o cliente precisa perguntar preço, tamanho e entrega por mensagem, um por um. Este projeto resolve isso:

1. O cliente abre o link do catálogo (pela bio do Instagram, por exemplo).
2. Escolhe os produtos, o tamanho e a quantidade.
3. Preenche nome, forma de entrega e forma de pagamento.
4. Toca em **"Enviar pedido no WhatsApp"**, e o WhatsApp do negócio abre com o pedido já escrito e o total calculado.

O lojista recebe o pedido organizado e só precisa confirmar.

## Como funciona

É um **site estático**: só HTML, CSS e JavaScript, sem servidor e sem banco de dados.

- **Dados do catálogo:** cada página tem um bloco `<script id="dados" type="application/json">` com o nome do negócio, o número do WhatsApp, os horários, os produtos, as formas de entrega e as formas de pagamento.
- **Sacola:** um JavaScript puro (sem framework) lê esse JSON, controla a sacola e calcula o total.
- **Envio pelo WhatsApp:** o pedido vira texto e é enviado pelo link oficial do WhatsApp:
  ```
  https://wa.me/55DDDNUMERO?text=<mensagem codificada>
  ```
  O link abre o app (no celular) ou o WhatsApp Web (no computador) com a mensagem pronta.
- **Aberto/fechado:** o horário de funcionamento é comparado com a hora de Brasília e aparece "Aberto agora" ou "Fechado".
- **Visual:** CSS responsivo pensado primeiro para celular, com modo escuro automático e fonte Inter (Google Fonts).

## Estrutura

```
catalogo-whatsapp/
├── index.html              # página de apresentação do serviço
├── demo-loja/
│   ├── index.html          # catálogo de loja de roupas
│   └── fotos/*.svg         # imagens de exemplo dos produtos
├── demo-lanchonete/index.html
└── demo-barbearia/index.html
```

## Como adaptar para um cliente

1. Copie a pasta da demo mais parecida com o negócio (por exemplo `demo-loja`).
2. No bloco `<script id="dados">`, troque:
   - `"nome"`: o nome do negócio;
   - `"whatsapp"`: o número com DDI e DDD, só dígitos (ex.: `5521999999999`). Se ficar vazio, o site funciona em modo demonstração e só mostra uma prévia do pedido;
   - `"itens"`: os produtos, preços e tamanhos;
   - `"horarios"`, `"entregas"` e `"pagamentos"`.
3. Troque os cards de produto no HTML e as imagens em `fotos/` pelas fotos reais (de preferência em `.jpg` ou `.webp`, na proporção 4:5).
4. Publique (veja abaixo).

## Como publicar (GitHub Pages)

O GitHub Pages hospeda sites estáticos de graça, direto de um repositório.

1. Suba os arquivos para um repositório público.
2. Vá em **Settings → Pages**.
3. Em *Source*, escolha **Deploy from a branch**, depois a branch **main** e a pasta **/ (root)**, e clique em **Save**.
4. Em 1 ou 2 minutos o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Para rodar localmente, basta abrir o `index.html` no navegador, ou usar:
```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Tecnologias

- HTML5 e CSS3 (grid, flexbox, `light-dark()` para o modo escuro)
- JavaScript puro (ES6+)
- Links `wa.me` da API de clique para conversar do WhatsApp
- GitHub Pages para hospedagem

## Autor

Feito por **Davi Ricardo**, Rio de Janeiro (Tijuca).
Quer um catálogo assim para o seu negócio? [Fale comigo no WhatsApp](https://wa.me/5521973933315).
GitHub: [@DaviHonorioDEV](https://github.com/DaviHonorioDEV)

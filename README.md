<p align="right">
  <strong>Português</strong> · <a href="README.en-US.md">English</a>
</p>

<p align="center">
  <img src="assets/hamb-1.png" alt="Hambúrguer" width="120" />
</p>

<h1 align="center">Cardápio Online</h1>

<p align="center">
  Cardápio digital responsivo da "Hamburgueria Dev": o cliente escolhe lanches e bebidas, monta o carrinho, informa o endereço e envia o pedido pronto pelo WhatsApp da loja. Feito em HTML, JavaScript puro e Tailwind CSS, sem backend — o horário de funcionamento (18h às 22h) é verificado no navegador antes de liberar o pedido.
</p>

<p align="center">
  <a href="https://cardapio-online-wine.vercel.app"><img alt="Site na Vercel" src="https://img.shields.io/badge/site-Vercel-000000?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-16a34a?style=flat-square"></a>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="WhatsApp" src="https://img.shields.io/badge/pedido-WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,tailwind" alt="HTML, CSS, JavaScript e Tailwind" />
</p>

<p align="center">
  <a href="#-começando">Começando</a> ·
  <a href="#️-executando-os-testes">Testes</a> ·
  <a href="#-implantação">Implantação</a> ·
  <a href="#️-construído-com">Construído com</a> ·
  <a href="#️-colaborando">Colaborando</a> ·
  <a href="#-licença">Licença</a>
</p>

## 🚀 Começando

Essas instruções permitirão que você obtenha uma cópia do projeto em operação na sua máquina local para fins de desenvolvimento e teste.

Consulte **[Implantação](#-implantação)** para saber como publicar o cardápio.

### 📋 Pré-requisitos

Um navegador atual. Para alterar o visual, também é preciso o [Node.js](https://nodejs.org/) (que já traz o `npm`) para recompilar o Tailwind CSS:

```bash
node --version && npm --version
```

### 🔧 Instalação

Clone o repositório e instale a dependência de desenvolvimento:

```bash
git clone https://github.com/luisgazola/cardapio-online.git
cd cardapio-online
npm install
```

Deixe o Tailwind recompilando `styles/output.css` enquanto você edita:

```bash
npm run dev
```

Em outro terminal, sirva a pasta e abra `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

Para uma pequena demonstração, adicione alguns itens ao carrinho, informe um endereço e clique em **Enviar**: entre 18h e 22h, abre-se o WhatsApp com a mensagem do pedido; fora desse horário, aparece um aviso de loja fechada.

> [!TIP]
> O número da loja fica na constante `phone` em [`script.js`](script.js) (`5511999999999` é só um exemplo), e o horário em `checkRestaurantOpen()`. Os itens do cardápio estão em [`index.html`](index.html), nos atributos `data-name` e `data-price`.

## ⚙️ Executando os testes

O projeto ainda não tem testes automatizados.

### 🔩 Analise os testes de ponta a ponta

Por enquanto, valide o fluxo completo no navegador, porque ele envolve carrinho, validação do endereço, horário e WhatsApp:

```text
1. Adicionar e remover itens do carrinho e conferir o total
2. Tentar finalizar sem endereço (deve exibir o aviso)
3. Finalizar dentro e fora do horário de funcionamento
4. Conferir a mensagem gerada no WhatsApp
```

### ⌨️ E testes de estilo de codificação

Gere o CSS minificado para conferir que todas as classes do Tailwind usadas no HTML e no JavaScript continuam compilando sem erro:

```bash
npm run build:css
```

## 📦 Implantação

O site é publicado na **[Vercel](https://vercel.com/)** em [cardapio-online-wine.vercel.app](https://cardapio-online-wine.vercel.app): cada push na `main` gera um deploy de produção e cada pull request ganha um deploy de prévia.

Como o site é estático, gere o CSS com `npm run build:css` e versione o `styles/output.css` antes do push. Antes de publicar para um cliente real, troque o número do WhatsApp em `script.js`.

## 🛠️ Construído com

* HTML5 e JavaScript puro - Estrutura e lógica do carrinho
* [Tailwind CSS 3](https://tailwindcss.com/) - Estilização utilitária
* [Toastify JS](https://apvarun.github.io/toastify-js/) - Notificações
* [Font Awesome 6](https://fontawesome.com/) - Ícones
* [WhatsApp (wa.me)](https://faq.whatsapp.com/5913398998672934) - Envio do pedido
* [Vercel](https://vercel.com/) - Hospedagem

## 🖇️ Colaborando

Por favor, leia o [CONTRIBUTING.md](CONTRIBUTING.md) para obter detalhes sobre o nosso código de conduta e o processo para nos enviar pull requests.

## 📌 Versão

Nós usamos [SemVer](https://semver.org/lang/pt-BR/) para controle de versão. Para as versões disponíveis, observe as [tags neste repositório](https://github.com/luisgazola/cardapio-online/tags).

## ✒️ Autores

* **Luís Fernando Gazola** - *Trabalho inicial* - [luisgazola](https://github.com/luisgazola)

Você também pode ver a lista de todos os [colaboradores](https://github.com/luisgazola/cardapio-online/graphs/contributors) que participaram deste projeto.

## 📄 Licença

Este projeto está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🎁 Expressões de gratidão

* Deixe uma ⭐ no repositório;
* Conte a outras pessoas sobre este projeto 📢;
* Pague um lanche para quem está aprendendo com você 🍔;
* Um agradecimento publicamente 🫂.

---

<p align="center">
  ⌨️ com ❤️ por <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>

<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="assets/hamb-1.png" alt="Burger" width="120" />
</p>

<h1 align="center">Cardápio Online</h1>

<p align="center">
  Responsive digital menu for "Hamburgueria Dev": customers pick burgers and drinks, build a cart, enter their address and send the ready-made order to the store's WhatsApp. Built with HTML, plain JavaScript and Tailwind CSS, with no backend — opening hours (6 pm to 10 pm) are checked in the browser before the order is allowed.
</p>

<p align="center">
  <a href="https://cardapio-online-wine.vercel.app"><img alt="Site on Vercel" src="https://img.shields.io/badge/site-Vercel-000000?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-16a34a?style=flat-square"></a>
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white">
  <img alt="WhatsApp" src="https://img.shields.io/badge/order-WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white">
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,tailwind" alt="HTML, CSS, JavaScript and Tailwind" />
</p>

<p align="center">
  <a href="#-getting-started">Getting started</a> ·
  <a href="#️-running-the-tests">Tests</a> ·
  <a href="#-deployment">Deployment</a> ·
  <a href="#️-built-with">Built with</a> ·
  <a href="#️-contributing">Contributing</a> ·
  <a href="#-license">License</a>
</p>

## 🚀 Getting started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

See **[Deployment](#-deployment)** for how to publish the menu.

### 📋 Prerequisites

A modern browser. To change the styling you also need [Node.js](https://nodejs.org/) (which ships with `npm`) to rebuild Tailwind CSS:

```bash
node --version && npm --version
```

### 🔧 Installing

Clone the repository and install the development dependency:

```bash
git clone https://github.com/luisgazola/cardapio-online.git
cd cardapio-online
npm install
```

Keep Tailwind rebuilding `styles/output.css` while you edit:

```bash
npm run dev
```

In another terminal, serve the folder and open `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

For a quick demo, add a few items to the cart, enter an address and click **Enviar**: between 6 pm and 10 pm, WhatsApp opens with the order message; outside those hours, a "store closed" notice appears.

> [!TIP]
> The store number is the `phone` constant in [`script.js`](script.js) (`5511999999999` is only an example), and the hours are in `checkRestaurantOpen()`. Menu items live in [`index.html`](index.html), in the `data-name` and `data-price` attributes.

## ⚙️ Running the tests

The project has no automated tests yet.

### 🔩 Break down into end to end tests

For now, check the whole flow in the browser, since it involves the cart, address validation, opening hours and WhatsApp:

```text
1. Add and remove cart items and check the total
2. Try to check out without an address (a warning should appear)
3. Check out inside and outside opening hours
4. Check the message generated in WhatsApp
```

### ⌨️ And coding style tests

Build the minified CSS to make sure every Tailwind class used in the HTML and JavaScript still compiles without errors:

```bash
npm run build:css
```

## 📦 Deployment

The site is published on **[Vercel](https://vercel.com/)** at [cardapio-online-wine.vercel.app](https://cardapio-online-wine.vercel.app): every push to `main` triggers a production deploy and every pull request gets a preview deploy.

Since the site is static, build the CSS with `npm run build:css` and commit `styles/output.css` before pushing. Before publishing for a real customer, replace the WhatsApp number in `script.js`.

## 🛠️ Built with

* HTML5 and plain JavaScript - Structure and cart logic
* [Tailwind CSS 3](https://tailwindcss.com/) - Utility-first styling
* [Toastify JS](https://apvarun.github.io/toastify-js/) - Notifications
* [Font Awesome 6](https://fontawesome.com/) - Icons
* [WhatsApp (wa.me)](https://faq.whatsapp.com/5913398998672934) - Order delivery
* [Vercel](https://vercel.com/) - Hosting

## 🖇️ Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📌 Versioning

We use [SemVer](https://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/luisgazola/cardapio-online/tags).

## ✒️ Authors

* **Luís Fernando Gazola** - *Initial work* - [luisgazola](https://github.com/luisgazola)

See also the list of [contributors](https://github.com/luisgazola/cardapio-online/graphs/contributors) who participated in this project.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎁 Acknowledgements

* Leave a ⭐ on the repository;
* Tell other people about this project 📢;
* Buy a burger for someone learning alongside you 🍔;
* Say thanks publicly 🫂.

---

<p align="center">
  ⌨️ with ❤️ by <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>

<p align="center"><img src="assets/banner.svg" width="100%" alt="NotJar: open source, self-hosted session replay and web analytics" /></p>

# NotJar: Open Source, Self-Hosted Hotjar Alternative

NotJar records how people use your website and lets you replay their sessions. You host it yourself, so visitor data stays on your own servers.

[Live demo](https://not-jar.vercel.app) | [Quick start](#quick-start-with-docker) | [Add the tracker](#add-the-tracker-to-your-site)

## Features

- **Session replay:** watch mouse movement, clicks, scrolling and page changes
- **Event timeline:** every interaction in a session, in order
- **Multiple websites:** run several projects from one dashboard
- **Lightweight tracker:** one plain JavaScript file with no dependencies
- **Single-page app support:** picks up URL changes without a page reload
- **Cookieless:** uses browser storage instead of cookies
- **Heatmaps:** planned

### What the tracker records

Pointer position, clicks, scroll depth, page URLs, referrer, screen size and browser user agent. For clicks it also stores the element's tag, id, class and the first 50 characters of its text. It doesn't record keystrokes. The server stores visitor IP addresses, so tell your visitors and check your local privacy rules.

## Tech stack

Next.js, Tailwind CSS, Node.js, Express, TypeScript, PostgreSQL, Prisma and Docker.

## Quick start with Docker

You need Docker and Docker Compose.

```bash
git clone https://github.com/sentu1993/NotJar.git
cd NotJar
cp .env.example .env
docker-compose up -d --build
docker-compose exec api npx prisma migrate dev --name init
```

Open the dashboard at `http://localhost:3000`. The API runs on port `5000`.

Before you deploy, change `JWT_SECRET` and the database password in `.env` and `docker-compose.yml`. NotJar is at an early stage, so keep the dashboard on a private network or behind your own login.

## Add the tracker to your site

Create a project in the dashboard, then paste its script into the `<head>` of your website:

```html
<script>
  (function(n,o,t,j,a,r){
    n.NotJarId=j; a=o.getElementsByTagName('head')[0];
    r=o.createElement('script'); r.async=1;
    r.src='http://your-server:5000/tracker.js?id='+j;
    a.appendChild(r);
  })(window,document,0,'YOUR_PROJECT_ID');
</script>
```

Visit your site, click around, then open the project in NotJar and choose **Replay**.

## Run without Docker

```bash
# API
cd backend
npm install
cp ../.env.example .env
npx prisma migrate dev
npm run dev

# Dashboard, in a second terminal
cd frontend
npm install
npm run dev
```

## Project structure

```text
backend/    Express API and Prisma schema
frontend/   Next.js dashboard
tracker/    JavaScript tracking script
```

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)

## About the author

Built by [Souptik Guha Roy](https://github.com/sentu1993), AI engineer and technical virtual assistant. See more work at [souptik.site](https://souptik.site).

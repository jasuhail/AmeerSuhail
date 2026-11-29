# Ameer Suhail – Portfolio

Personal portfolio of **Ameer Suhail**, Senior Cloud & DevSecOps Architect (Azure & AWS | Kubernetes, Terraform, GitOps and Platform Engineering).

🔗 Live site: https://jasuhail.github.io/AmeerSuhail/

## Stack

- Single static page: `index.html` (HTML, CSS and a little vanilla JS, no build step)
- Hosted on GitHub Pages (deploy from `main`), also deployable to Netlify
- Container image based on the official `nginx:alpine`

## Run locally

```bash
# Plain static server
python3 -m http.server 8080
# or with Docker
docker build -t ameer-portfolio .
docker run --rm -p 8080:80 ameer-portfolio
```

Then open http://localhost:8080.

## Structure

```
index.html            # the whole site
assets/images/        # profile photo and favicon
Dockerfile            # nginx:alpine image serving the site
```

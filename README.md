# Racing Alerts shell package

This is the corrected Hostinger-ready package.

## Why this version is better

This package does not rely on local bind mounts in Docker Compose. Instead, the site is copied into a custom image during the Docker build, which is a safer structure for GitHub-backed deployment workflows.[cite:16]

## Folder structure

- `docker-compose.yml`
- `Dockerfile`
- `README.md`
- `public/index.html`

## How to use it

1. Upload the full contents of this package to a GitHub repository.
2. Keep the file structure unchanged.
3. In Hostinger Docker Manager, use **Compose from URL** and provide the raw URL of `docker-compose.yml`, or use a GitHub repository deployment flow if available.[cite:16][cite:33]
4. Deploy the project.
5. Open `http://153.92.210.80:8080` after the build completes.

## Expected result

You should see the Racing Alerts static landing shell on port 8080.

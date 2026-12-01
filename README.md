# LN FILE HOST (Render)
Host ZIP and HTML files only. ZIP links download; HTML links open in the browser.

## Deploy
1. Upload this folder to a GitHub repository.
2. On Render, create a Web Service from the repo.
3. Build command: `npm install`
4. Start command: `npm start`
5. Add a Persistent Disk, mount path `/var/data` (paid Render disk required).
6. Set environment variables: `STORAGE_DIR=/var/data/files`, `MAX_FILE_MB=500`, `ADMIN_KEY` to a strong secret.
7. Deploy.

## Admin API
List files: `GET /api/admin/files` with header `x-admin-key: YOUR_ADMIN_KEY`
Delete file: `DELETE /api/admin/files/FILE_ID` with the same header.

Note: HTML files are served inline and can execute JavaScript. Only host HTML you trust. This is a public uploader; abuse protection/rate limiting and content moderation are recommended before public production use. Render's ephemeral filesystem is not durable; use a persistent disk.

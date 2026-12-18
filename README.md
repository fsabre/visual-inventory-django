# Visual-Inventory

Collaboratively organize your physical storage location and easily find the places to store a thing, or the places to
fetch this thing.

You can fill your global physical storage with several sublocations, that will contain their own sublocations, etc.

## Deployement

Start by cloning the project.

```bash
git clone https://github.com/fsabre/visual-inventory-django.git
cd visual-inventory-django/
```

Configure the environment variables by copying the default environment file.

```bash
cp .env.default .env
```

Edit the `.env` file and change the values, espacially the replace the `...` placeholders.

Then, build and start the application using Docker Compose.

```bash
docker compose up -d
```

The admin dashboard will be available at http://localhost:8000/admin.
You'll need a superuser account to use it, you can create one by running the following command:

```bash
docker compose exec -it backend /venv/bin/python manage.py createsuperuser
```

## HTTPS

By default, the application is served over HTTP on port 8000.

Edit the Caddyfile and remove the `http://` prefix, then add a `tls` block inside the site:

```bash
- http://{$APP_HOST}:8000 {
+ {$APP_HOST}:8000 {
+     tls {
+         issuer acme {
+             dir https://ca.your-domain.lan:9000/acme/acme/directory
+             email your@email.com
+             trusted_roots /root/root-ca.crt
+         }
+     }   
```

If you are using Let's Encrypt instead of an internal CA, simply remove the `tls` block.

Copy your CA root certificate (`root-ca.crt`) into the project folder, next to `compose.yml`.

Edit the `compose.yml` to expose port 80 (for the ACME validation) and mount the certificate into the Caddy container:

```bash
services:
  frontend:
    volumes:
+     - ./root-ca.crt:/root/root-ca.crt:ro
    ports:
+     - "80:80"
```

## Run Locally

Start by cloning the project.

```bash
git clone https://github.com/fsabre/visual-inventory-django.git
cd visual-inventory-django/
```

Install the backend.

```bash
python -m venv venv  # Maybe python3 depending on your system
source venv/bin/activate
pip install -r requirements.txt
cd src/
python manage.py migrate
python manage.py createsuperuser
```

Install the frontend.

```bash
cd frontend/
npm install
```

Then, when you want to run the backend :

```bash
source venv/bin/activate
cd src/
python manage.py runserver localhost:8000
```

The admin dashboard will be available at http://localhost:8000/admin.

And to run the frontend :

```bash
cd frontend/
npm run dev
```

The user app will be available at http://localhost:5173/.

## TODO

### Features

- Add an editable state for locations (to tidy, to label, done)

### Fix

- Optimize queries

### Deployment

- Add an alternative configuration for development
- Add HTTPS support

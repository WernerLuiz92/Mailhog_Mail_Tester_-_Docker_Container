# 🐗 📨 MailHog Mail Tester

A standalone local SMTP server for testing emails with MailHog.

Run it once with Docker Compose and configure multiple applications to send their emails to it. Messages are available in the web interface and persisted locally, so you can inspect them after restarting the container.

## Getting started

### Prerequisites

- Docker with Docker Compose.

### Start MailHog

```bash
git clone https://github.com/WernerLuiz92/mailhog_mail_tester.git
cd mailhog_mail_tester
docker compose up -d
```

Open the web interface at [http://localhost:8025](http://localhost:8025). The default SMTP port is `1025`. To change the published ports, set `SMTP_PORT` and `MAILHOG_UI_PORT` in the project's `.env` file:

```dotenv
SMTP_PORT=1025
MAILHOG_UI_PORT=8025
```

If you change a port, use the new value in the web address or application SMTP configuration. Run `docker compose up -d` again to apply changes. The container is configured to restart automatically; Docker itself must also be running.

## Configure an application

Use the published SMTP port (`1025` by default) and select a host reachable from the application:

| Application location | SMTP host |
| --- | --- |
| Another Docker container using Docker Desktop | `host.docker.internal` |
| Local machine or WSL | `127.0.0.1`, when the published port is reachable there |

`host.docker.internal` was tested with Docker Desktop. Other Docker setups may require additional host configuration. The address `127.0.0.1` inside a container refers to that container, not the MailHog host.

For example, a Laravel application running in another container can use:

```dotenv
MAIL_MAILER=smtp
MAIL_HOST=host.docker.internal
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=teste@example.com
MAIL_FROM_NAME="${APP_NAME}"
```

For an application running locally, replace `MAIL_HOST` with `127.0.0.1`. If Laravel has cached its configuration, run `php artisan config:clear` in the application environment after changing its `.env` file. Send a test email from the application and check the MailHog web interface.

## Message storage

MailHog stores messages in `storage/mail` using Maildir. They remain available after restarting or recreating the container as long as that directory is kept. Each stored file contains the full email; attachments are MIME parts of the message and can also be downloaded through the web interface.

Stored messages are ignored by the project's `.gitignore`; avoid committing emails or attachments containing application data.

## Stop the service

```bash
docker compose down
```

This stops and removes the container and its Compose network. Messages in `storage/mail` remain on disk.

## Network access

The Compose configuration publishes the SMTP and web ports on all host interfaces. Depending on your firewall and network, other machines may be able to access them. Restrict access as appropriate for your environment.

## Contributing

Contributions are welcome! Open an issue or submit a pull request with your suggestions.

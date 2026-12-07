# 🐗 📨 MailHog Mail Tester

This repository contains a Docker Compose file for setting up a service to test emails via SMTP using the MailHog tool.

## 📖 Instructions

1. 💾 Clone this repository
    ```bash
        git clone https://github.com/WernerLuiz92/mailhog_mail_tester.git
    ```
2. ⚙️ Configure the desired SMTP port (default is 1025) and UI port (default is 8025) in the `.env` file.
3. 📂 Open a terminal and navigate to the project folder.
    ```bash
        cd mailhog_mail_tester
    ```
4. 🛠️ Build the Docker image. Run in the terminal.
    ```bash
        docker-compose build --no-cache
    ```
5. 🪄 Run the Docker container.
    ```bash
        docker-compose up -d
    ```
6. 🥳 Test your emails. And be happy. 🥳


## Contributing

Contributions are welcome! If you find any issues or have suggestions for improvements, please open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

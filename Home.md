# Free hosting of Canva using github

Short document describing howto achieve free hosting using github, with your custom domain.

## Setup GitHub

1. You need to have a GitHub account
2. Create a New Repository: Go to GitHub and create a new repository. Name it as username.github.io (for a personal site) or any name you prefer (For simplicity, initialize the repository with a README file)
3. Verify that username.github.io is active
4. Create a file called CNAME in your repo(username.github.io) with desired domain: "page.mydomain.com"

## Domain
1. Access your DNS-records via editor or in Bind.
2. Create a CNAME like subdomain: page.mydomain.com point it to: user.github.io (this may take a while. verify domain with nslookup, dig or host to determine whether or not your changes have been propagated)

To add a layer of security in GitHub:
1. Click on your picture/account in the upper right corner. And choose settings.
2. Select "Pages", add your domain/subdomain and follow the instructions.
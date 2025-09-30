# [DyingStar - Webapp] Tools

Please install following tools

| Tool                              | Version           | Required |
| --------------------------------- | ----------------- | -------- |
| [Node.js](https://nodejs.org/en)  | 22.14.0 or higher | Yes      |
| [Docker](https://www.docker.com/) | 28.4.0 or higher  | Yes      |
| [Git](https://git-scm.com/)       | 2.50.0 or higher  | Yes      |
| [pnpm](https://pnpm.io/)          | 10.0.0 or higher  | Yes      |

# Git command-line configuration

Make sure you have configured your user with Git. This information will be used by Git.

```
git config --global user.name "Your Fullname"
git config --global user.email "Your Email"
```

Windows users should use Git bash for better command-line experience. If you are not well-versed with Git then you can read the [tutorial](https://github.com/shekhargulati/git-the-missing-tutorial).

# Connecting to Github using SSH

Refer to this [link](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh) to setup SSH for your Github account.

# Get your access to the repository

Ask to the Website Lead on this [discord channel](https://discord.com/channels/1399325839665004554/1417133740810833940) to get push permissions to the repository.

# Clone the application

Clone the application using the following command.

```
git clone git@github.com:DyingStar-game/website.git
```

# Building the application

To build the application please run following command.

```
pnpm install
pnpm dev
```

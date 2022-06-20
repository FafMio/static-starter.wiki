<h1 align="center">Syl-Web - Static Starter 🚀</h1>
<h3 align="center">A Static Starter to make Static Website Creation easily using Twig, Sass and CI/CD with Github Actions</h3>

## 🚀 Github Action Requirments for CI/CD
Go to this link : https://github.com/{user}/{repository}/actions and add those following <strong>Action Secret</strong> to your project.
The deploy start on every Pull Request into the main branches. So be carefull to push your changes into à different branche and then, create a Pull Request to main.

Actions Secrets to add :
- `DEPLOY_DEST` Folder where the build will be uploaded using `rsync`.
- `SSH_HOST` Should I really need to explain why ?
- `SSH_PORT`
- `SSH_USER`
- `SSH_KEY` Private key for your destination server user.
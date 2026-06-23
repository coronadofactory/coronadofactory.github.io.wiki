
# Guía de Unix, DevOps, Docker y Despliegue

### Unix / Linux
* [Maximize Linux](https://www.linux.com/)
* [Linux Commands Map](https://linuxmap.readthedocs.io/)
* [Linux Performance](https://www.brendangregg.com/linuxperf.html)
* [Unix/Linux Shell Basic Operators](https://www.tutorialspoint.com/unix/unix-shell-operators.htm)

### Directorios Unix
* [Filesystem Hierarchy Standard (FHS)](https://refspecs.linuxfoundation.org/fhs.shtml)
* [Linux Directory Structure Simplified](https://www.geeksforgeeks.org/linux-file-system-structure/)

### Estructura de directorios típica (Resumen)
* `/opt/<provider>/<app>`
* `/var/opt/<provider>/<app>`
* `/etc/opt/<provider>/<app>`
* `/var/data`, `/var/log`, `/var/cache`, `/var/lib`, `/tmp`
* `/usr/local/bin`, `/usr/local/lib`, `/usr/local/share`

### OpenSSH / OpenSSL
* [OpenSSL Cookbook](https://www.feistyduck.com/books/openssl-cookbook/)
* [Password protected gzip files](https://www.cyberciti.biz/faq/unix-linux-create-password-protected-gzip-files/)
* [Configurar SSH sin contraseña](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)
* [Cambiar contraseña Linux (Hostinger)](https://www.hostinger.es/tutoriales/cambiar-contrasena-linux)
* [Using ssh-keygen](https://www.ssh.com/academy/ssh/keygen)

### Docker
* [Containerized Docker Applications Lifecycle](https://docs.docker.com/develop/dev-best-practices/)
* [Docker Cloud: Creación y despliegue](https://www.arsys.es/blog/docker-cloud-creacion-despliegue-contenedor)
* [Run Nginx in Docker on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-run-nginx-in-a-docker-container-on-ubuntu-22-04)

### Despliegue y Compose
* [Docker Compose Overview](https://docs.docker.com/compose/)
* [Awesome Compose (Ejemplos)](https://github.com/docker/awesome-compose)
* [Docker + Node.js (Guía)](https://www.docker.com/blog/getting-started-with-docker-using-node-jspart-i/)

### DevOps, ITIL & Swagger
* [DevSecOps Maturity Model](https://owasp.org/www-project-devsecops-maturity/)
* [DevOps Tools Guide](https://xebialabs.com/periodic-table-of-devops-tools/)
* [ITIL (Atlassian Guide)](https://www.atlassian.com/itsm/itil)
* [Swagger UI](https://swagger.io/docs/open-source-tools/swagger-ui/usage/installation/)

### Webpack, Maven & GitHub
* [Webpack Getting Started](https://webpack.js.org/guides/getting-started/)
* [Upload Maven artifact to GitHub Packages](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry)
* [GitHub REST API](https://docs.github.com/en/rest)
* [Markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github)


# Webpack

### Install

      npm init -y
      npm install webpack --save-dev
      npm install webpack-dev-server --save-dev
      npm install webpack-cli --save-dev
      npm install html-webpack-plugin --save-dev 

### package.json

      "scripts": {
        "start": "webpack serve --open",
        "build": "webpack"
      },

### References Webpach

* [DevServer](https://webpack.js.org/configuration/dev-server/)

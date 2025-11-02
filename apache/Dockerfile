FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Instalación de dependencias del sistema, PPA de PHP, PHP y extensiones
RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y software-properties-common && \
    add-apt-repository ppa:ondrej/php && \
    apt-get update && \
    # Instalar Apache, PHP y todas las extensiones
    apt-get install -y \
    # Servidor web
    apache2 libapache2-mod-php8.3 \
    # PHP Core y CLI
    php8.3 php8.3-cli php8.3-common \
    # Extensiones base de Laravel/Filament
    php8.3-mysql php8.3-zip php8.3-gd php8.3-mbstring php8.3-curl php8.3-xml php8.3-bcmath php8.3-opcache php8.3-pdo php8.3-fileinfo php8.3-exif php8.3-intl \
    # Extensiones adicionales de tu lista
    php8.3-calendar php8.3-ffi php8.3-ftp php8.3-gettext php8.3-readline php8.3-shmop php8.3-sockets php8.3-sysvmsg php8.3-sysvsem php8.3-sysvshm php8.3-xsl \
    # Otras utilidades
    openssl nano graphicsmagick imagemagick ghostscript mysql-client iputils-ping locales sqlite3 ca-certificates curl unzip && \
    # Limpieza
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Instalar composer
RUN curl -sS https://getcomposer.org/installer | php && \
    mv composer.phar /usr/local/bin/composer && \
    chmod +x /usr/local/bin/composer

# Set locales
RUN locale-gen en_US.UTF-8 en_GB.UTF-8 de_DE.UTF-8 es_ES.UTF-8 fr_FR.UTF-8 it_IT.UTF-8 km_KH sv_SE.UTF-8 fi_FI.UTF-8

# Configure apache
RUN a2enmod rewrite
RUN echo "ServerName localhost" | tee /etc/apache2/conf-available/servername.conf
RUN a2enconf servername

# Configure vhost for TYPO3 (Comentado como en tu original)
#COPY typo3.conf /etc/apache2/sites-available/
#RUN a2dissite 000-default
#RUN a2ensite typo3.conf

# Configurar PHP para mejor uso de RAM y CPU
# Nota: Esto ahora funcionará porque libapache2-mod-php8.3 está instalado
RUN sed -i 's/memory_limit = .*/memory_limit = 1024M/' /etc/php/8.3/apache2/php.ini && \
    sed -i 's/max_execution_time = .*/max_execution_time = 3000/' /etc/php/8.3/apache2/php.ini && \
    sed -i 's/upload_max_filesize = .*/upload_max_filesize = 1024M/' /etc/php/8.3/apache2/php.ini && \
    sed -i 's/post_max_size = .*/post_max_size = 512M/' /etc/php/8.3/apache2/php.ini

# Exponer puertos
EXPOSE 80 8080 443

WORKDIR /var/www/html

#RUN rm index.html

HEALTHCHECK --interval=5s --timeout=3s --retries=3 CMD curl -f http://localhost || exit 1

# Iniciar Apache
CMD ["apachectl", "-D", "FOREGROUND"]


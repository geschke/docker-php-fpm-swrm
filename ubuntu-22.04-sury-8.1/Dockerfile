# SPDX-License-Identifier: MIT
# Copyright (c) 2018-2026 Ralf Geschke

FROM ubuntu:jammy-20261214.1

LABEL org.opencontainers.image.authors="Ralf Geschke <ralf@kuerbis.org>"
LABEL org.opencontainers.image.licenses="MIT"

LABEL maintainer="Ralf Geschke <ralf@kuerbis.org>"
LABEL last_changed="2026-12-17"

# Install PHP 8.1 with some libraries from sury PPA
RUN export DEBIAN_FRONTEND=noninteractive  \
  && apt-get update \
	&& apt-get -y upgrade \
	&& apt-get -y dist-upgrade \
	&& apt-get install -y ca-certificates locales software-properties-common curl \
  && curl -sSLo /tmp/debsuryorg-archive-keyring.deb https://packages.sury.org/debsuryorg-archive-keyring.deb \
  && dpkg -i /tmp/debsuryorg-archive-keyring.deb \
  && sh -c 'echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" > /etc/apt/sources.list.d/php.list' \
    && apt-get update \
	&& localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8 \
	&& apt-get install -y git ssmtp wget \
	&& apt-get install -y php8.1-fpm \
	php8.1-curl php8.1-mysql php8.1-intl \
    php8.1-mbstring php8.1-bz2 php8.1-pgsql php8.1-xml php8.1-xsl php8.1-sqlite3 \
	php8.1-opcache php8.1-zip php8.1-gd php8.1-redis php8.1-memcache php8.1-memcached \
	php8.1-mongodb php8.1-mcrypt php8.1-bcmath php8.1-protobuf php8.1-imagick \
	&& apt-get -y upgrade \
	&& rm -rf /var/lib/apt/lists/* 
	
	#\
#	&& cp /usr/share/zoneinfo/Etc/UTC /etc/localtime
# php-recode

ENV LANG=en_US.utf8

# Install composer
COPY install-composer.sh /tmp 
RUN cd /tmp/ \
  && sh install-composer.sh \
	&& mv /tmp/composer.phar /usr/local/bin/composer \
	&& rm install-composer.sh

# taken from official Docker PHP image
RUN set -ex \
	&& cd /etc/php/8.1/fpm \
	&& mkdir /run/php \
	&& { \
	echo '[global]'; \
	echo 'error_log = /proc/self/fd/2'; \
	echo; \
	echo '[www]'; \
	echo '; if we send this to /proc/self/fd/1, it never appears'; \
	echo 'access.log = /proc/self/fd/2'; \
	echo; \
	echo 'clear_env = no'; \
	echo; \
	echo '; Ensure worker stdout and stderr are sent to the main error log.'; \
	echo 'catch_workers_output = yes'; \
	} | tee pool.d/docker.conf \
	&& { \
	echo '[global]'; \
	echo 'daemonize = no'; \
	echo; \
	echo '[www]'; \
	echo 'listen = [::]:9000'; \
	} | tee pool.d/zz-docker.conf


WORKDIR /usr/share/nginx/html

EXPOSE 9000

CMD ["php-fpm8.1"]

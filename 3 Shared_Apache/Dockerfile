FROM debian:latest

WORKDIR /

RUN apt update
RUN apt-get update
RUN apt-get -y install apache2

COPY ./websites /var/www/html

CMD ["apache2ctl", "-D", "FOREGROUND"]




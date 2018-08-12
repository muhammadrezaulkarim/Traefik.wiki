Letsencrypt configuration (Traefik ACME configuration) requires access to the Internet and registered DNS domain. The example is based on localhost domain. So, we created a self-signed certificate and key for the application using the following command and put in the '/c/Users/r_kar/traefik/certs' directory:


sudo openssl req -x509 -out localhost.crt -keyout localhost.key -newkey rsa:2048 -nodes -sha256

 

To use non-registered domains (e.g. myexample.com), put an entry in the relevant hosts file (e.g. /etc/hosts in Linux) on the machines that will access the app (including the Docker host)


****Required permissions:****

sudo chmod 755 /c/Users/r_kar/traefik

sudo chmod 750 /c/Users/r_kar/traefik/certs

sudo chmod 750 /c/Users/r_kar/traefik/config


sudo chmod 644 /c/Users/r_kar/traefik/certs/localhost.crt

sudo chmod 600 /c/Users/r_kar/traefik/certs/localhost.key


****Docker deploy commands:****

docker network create --driver overlay appnet

docker stack deploy -c docker-compose-httpsforcing-noacme.yml traefik



****Verify the deployment****

curl https://localhost/nginx

curl https://localhost/apache

curl https://localhost/blog


curl http://localhost/nginx

curl http://localhost/apache

curl http://localhost/blog


curl http://$(docker-machine ip)/apache

curl http://$(docker-machine ip)/nginx

curl http://$(docker-machine ip)/blog


curl -iL http://$(docker-machine ip)/apache

curl -iL http://$(docker-machine ip)/nginx

curl -iL http://$(docker-machine ip)/blog


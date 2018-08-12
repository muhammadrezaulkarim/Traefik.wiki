Commands:

docker network create --driver overlay appnet

docker stack deploy -c docker-compose-httpsforcing-noacme.yml traefik


curl https://localhost/nginx

curl https://localhost/apache

curl https://localhost/blog


curl http://localhost/nginx

curl http://localhost/apache

curl http://localhost/blog
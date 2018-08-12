Commands:

docker network create --driver overlay appnet

docker stack deploy -c docker-compose-httpsforcing-noacme.yml traefik


curl http://localhost/nginx

curl http://localhost/apache

curl http://localhost/blog
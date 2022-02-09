### O que já temos?

No diretório /infrastructure há um docker-compose subindo uma infraestrutura básica com 

* Redis - usado como cache - pode ser acessado pelo nome `red-cache`
* RabbitMQ - para troca de mensagens - pode ser acessado pelo nome `red-rabbit`

O ambiente estará conectado através da network `micro-space-network`
### Serviço de postagem de mensagem

Esse serviço está sendo construído com as seguintes dependências

* cowboy - Servidor web leve
* jason - implementação simples e rápida para parsear json
* murmur - lib para calcular hash simples usando murmur3
* redix - conector simples com o Redis
* amqp - implementação do protocolo amqp connectando com rabbitmq

OBS: O Phoenix não foi usado nesse projeto devido a simplicidade dos requisitos. Mas se ele poderá ser utilizado caso julgue necessário

### Funcionamento

A idéia básica de implementação é :

1. Receber a mensagem via post ( atualmente operacional via http://localhost:8000/api/blog/create )
1. Gerar um hash da mensagem
1. Inserir o Hash no Redis
*  2. Se O Hash já existir no Redis, não prosseguir com a gravação da mensagem no banco e dar um retorno para o serviço.
*  2. Se o Hash não existir no Redis e for incluído normalmente, prosseguir com as próximas etapas.
1. Enviar uma mensagem com os dados a serem inseridos no banco de dados para uma Exchange/Tópico
1. Esse tópico deverá enviar a mensagem para as filas do banco de Escrita e para o banco de Leitura
1. Implementar o GenServer que pegará a mensagem da fila e armazenará nos bancos (No caso do banco de escrita, avaliar se vale a pena criar em um serviço separado.
1. Uma vez que o insert seja feito com sucesso, postar uma mensagem em uma nova fila ( a ser definida ) de OK para o payload informado.
1. Implementar um GenServer para ler a mensagem de OK do insert e :
*  2. Remover o hash referente ao payload do REDIS
*  2. Postar mensagem de sincronismo para o banco de Leitura apenas. Esse ponto precisa ser discutido pois, se a primeira mensagem enviada na exchange já disparou o payload para a fila de leitura, essa informação já estará no banco. No entanto em caso de erro na fila de escrita poderá haver uma falta de sincronia nas informações.
 

### O que já temos implementado??

* O endpoint http://localhost:8000/api/blog/create recebendo qualquer json ( ainda não há validação do payload). Para esse tema, validar se colocaremos o Phoenix ou seguiremos com a implementação na mão.

* A criação do hash com base no payload

* O insert no Redis do hash criado para possibilitar a idempotência

* O Server para enviar a mensagem para a Exchange.

* Além das configurações de conexão para Redis e Rabbit nas versões local, dev (usando `MIX_ENV=dev` ) e prod ( usando `MIX_ENV=prod` )


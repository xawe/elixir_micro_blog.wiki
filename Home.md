A idéia é implementar um microblog com apenas algumas poucas funcionalidades como :
* Enviar mensagem
* Seguir @
* Ler mensagens da própria @


![](https://github.com/xawe/elixir_micro_blog/blob/develop/misc/modeloV0.png)


O desenho acima é apenas um esboço levando em conta as seguintes premissas.

1) possibilidade de escalar os serviços de forma independente e resiliente
2) garantir a idempotência no verbo POST
3) Usar estratégias de sincronismo entre as bases de dados de leitura e escrita (CQRS)


***

### Construção



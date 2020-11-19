# Rotas:

## Obter a lista dos jogos mais populares

`GET /covida/topgames`

### Pesquisar jogos pelo nome

`GET /covida/games/{gamename}`

`PUT /covida/groups/{groupname}`
     
    Recebe descrição no body do pedido

`PUT /covida/groups/{groupname}`

    Recebe o novo nome e nova descrição no body do pedido

`GET /covida/groups`

`GET /covida/groups/{groupname}`

`POST /covida/groups/{groupname}/games`

    Recebe o nome do novo jogo a adicionar ao grupo no body do pedido

`DELETE /covida/groups/{groupname}/games/{gamename}`

`GET /covida/groups/{groupname}/ratedgames`




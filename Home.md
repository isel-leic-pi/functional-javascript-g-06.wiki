# Chelas Open VIDeogame Application (COVIDA)

The base URI for the COVIDA API is `/covida`.

COVIDA api uses **json** format for every request and response that have content on the body.

The next section describes the  API's availables end points.


***


## Get most popular games
```http
GET /covida/topgames
```
* Request:
    
    * URL example: `http://localhost:8000/covida/topgames?limit=1`
    * Path parameters: None
    * Query string:
        * limit - the maximum number of games returned 
    * Body: None

* Response:

    * Success:
        * Status code: 200
        * Content-Type: application/json
        * Body example:
        ``` json
            [
                {
                    "name": "Game 1",
                    "release date": "01/01/1971",
                    "genres": ["genre 1", "genre 2"],
                    "platforms": ["platfrom 1", "platform 2", "platform 3"], 
                    "rating": 80.0,
                    "description": "Description of the game"
                }
            ]
        ```
 
## Pesquisar jogos pelo nome

`GET /covida/games/{gamename}`

## Criar grupo atribuindo-lhe um nome e descrição

`PUT /covida/groups/{groupname}`
     
    Recebe descrição no body do pedido

## Editar grupo, alterando o seu nome e descrição

`PUT /covida/groups/{groupname}`

    Recebe o novo nome e nova descrição no body do pedido

## Listar todos os grupos

`GET /covida/groups`

## Obter os detalhes de um grupo, com o seu nome, descrição e nomes dos jogos que o constituem.

`GET /covida/groups/{groupname}`

## Adicionar um jogo a um grupo

`POST /covida/groups/{groupname}/games`

    Recebe o nome do novo jogo a adicionar ao grupo no body do pedido

## Remover um jogo de um grupo

`DELETE /covida/groups/{groupname}/games/{gamename}`

## Obter os jogos de um grupo que têm uma votação média (total_rating) entre dois valores (mínimo e máximo) entre 0 e 100, sendo estes valores parametrizáveis no pedido. Os jogos vêm ordenadas por ordem decrescente da votação média. 

`GET /covida/groups/{groupname}/ratedgames`




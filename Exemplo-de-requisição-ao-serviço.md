## Serviço base

O nó "TestNodeInvalidSuccess" possui dois endpoints cadastrados sendo:

     *  "http://www.mocky.io/v2/5bddddd22" - endpoint inválido 
     *  "http://www.mocky.io/v2/5bb03edc3100007f00fb60ea" - endpoint válido 

 ```json
    {
        "endpoints": [
            "http://www.mocky.io/v2/5bddddd22",
            "http://www.mocky.io/v2/5bb03edc3100007f00fb60ea"
        ],
        "method": "GET",
        "_id": "5bb03ef926b8ed03e0ac2618",
        "name": "TestNodeInvalidAndSuccess",
        "lastUpdate": "2018-09-30T17:50:44.850Z",
        "value": {
            "temperature": 22.6,
            "aquariumCicle": "ON"
        }
    }
```
Ao realizar uma requisição sobre os dados desse serviço é esperado:

* Como o primeiro endpoint está indisponível o dado deve ser buscado no segundo endpoint
* Com o sucesso da requisição a tag "value" precisa ser atualizada com o valor retornado pelo serviço
* A data da ultima atualização também precisa ser atualizada
* A próxima requisição deve pegar a resposta do cache (nesse teste está setado o tempo de refresh em 10 segundos)

# Configuração: 

 ![alt text](https://user-images.githubusercontent.com/20428703/46261076-3e711580-c4c5-11e8-8d39-0687acf85659.png)

# Primeira requisição:

 ![alt text](https://user-images.githubusercontent.com/20428703/46261077-3f09ac00-c4c5-11e8-8b13-47477f8a53a2.png)

# Logs do servidor:

 ![alt text](https://user-images.githubusercontent.com/20428703/46261079-3f09ac00-c4c5-11e8-8423-581e0afe5d70.png)

# Entidade atualizada:

 ```json
    {
        "endpoints": [
            "http://www.mocky.io/v2/5bddddd22",
            "http://www.mocky.io/v2/5bb03edc3100007f00fb60ea"
        ],
        "method": "GET",
        "_id": "5bb03ef926b8ed03e0ac2618",
        "name": "TestNodeInvalidAndSuccess",
        "lastUpdate": "2018-09-30T18:24:27.151Z",
        "value": {
            "temperature": 22.6,
            "aquariumCicle": "ON"
        }
    }
```

# Segunda requisição:

 ![alt text](https://user-images.githubusercontent.com/20428703/46261078-3f09ac00-c4c5-11e8-9225-68b5deb6b969.png)

# Logs do servidor:

 ![alt text](https://user-images.githubusercontent.com/20428703/46261080-3f09ac00-c4c5-11e8-982a-73fd16d4cec5.png)

# Resultados:

Na primeira requsição onde os valores de resposta não estava cacheados foram necessários 1658 ms para o cliente receber uma resposta , já na segunda com os valores válidos e cacheados foram necessários 371 ms o que corresponde a uma redução de 77,63 %. Com os valores cacheados é possível escalar o módulo de serviços para que a maioria das requsições tenham uma boa parformance e apenas a requsição com cache inválido irá até o endpoint do serviço buscar a informação.




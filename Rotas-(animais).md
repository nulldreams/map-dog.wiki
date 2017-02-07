# Rotas

- GET /animals 
 - Retorna um json com os animais cadastradas no banco.
```
[  
   {  
      "_id":"589866749059e8d016bd83d6",
      "tipo":"cachorro",
      "genero":"Macho",
      "idade":"10",
      "descricao":"Ele está sozinho e com frio",
      "__v":0,
      "updated_at":"2017-02-06T12:05:08.930Z",
      "created_at":"2017-02-06T12:05:08.928Z",
      "img":{  
         "data":"animal-1486382708919.png"
      },
      "localizacao":[  
         -51.93946481,
         -23.41721839
      ]
   },
   {  
      "_id":"5898d4a763035c5c2a9b8eaf",
      "tipo":"Gato",
      "genero":"Femea",
      "idade":"Velho",
      "descricao":"Está perdido!",
      "__v":0,
      "updated_at":"2017-02-06T19:55:19.074Z",
      "created_at":"2017-02-06T19:55:19.072Z",
      "img":{  
         "data":"animal-1486410919064.png"
      },
      "localizacao":[  
         -51.95,
         -23.43
      ]
   }
]
```

***

- GET /animal/:id
 - Retorna um json com os dados de um animal cadastrado no banco.

```
{  
   "_id":"589866749059e8d016bd83d6",
   "tipo":"cachorro",
   "genero":"Macho",
   "idade":"10",
   "descricao":"Ele está sozinho e com frio",
   "__v":0,
   "updated_at":"2017-02-06T12:05:08.930Z",
   "created_at":"2017-02-06T12:05:08.928Z",
   "img":{  
      "data":"animal-1486382708919.png"
   },
   "localizacao":[  
      -51.93946481,
      -23.41721839
   ]
}
```
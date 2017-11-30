# Campanha 

## Serviços

### Incluir 

**POST {{campanha-host}}/api/v1/campanhas**

Payload:
```
{
"nome":"Campanha4",
"time-coracao": {
	"id":"597f6269cce6ff5251a9da0f"
},
"data-inicio-vigencia":"01/09/2017",
"data-fim-vigencia":"10/12/2018"
}
```

### Alterar 

**PUT {{campanha-host}}/api/v1/campanhas/{id}**

Payload:
```
{
"nome":"Campanha4",
"time-coracao": {
	"id":"597f6269cce6ff5251a9da0f"
},
"data-inicio-vigencia":"01/09/2017",
"data-fim-vigencia":"10/12/2018"
}
```

### Remover e consultar 

**DELETE / GET {{campanha-host}}/api/v1/campanhas/{id}**

### Listar

**GET {{campanha-host}}/api/v1/campanhas**

# Sócio Torcedor 

## Serviços

### Incluir 

**POST {{socio-torcedor-host}}/api/v1/socios-torcedores

Payload:
```
{
"nome":"Anderson Silva",
"email":"infoander2@gmail.com",
"time-coracao": {
	"id":"597f6269cce6ff5251a9da0f"
},
"data-nascimento":"27/11/1987"
}
```





## Build images
```
$docker compose -f docker-compose-kong.yml build
```

## Create containers of api
```
$docker compose -f docker-compose-kong.yml up -d java_multi
$docker compose -f docker-compose-kong.yml ps

$docker compose -f docker-compose-kong.yml up -d python
$docker compose -f docker-compose-kong.yml ps
```

## Create API gateway with Kong
```
$docker compose -f docker-compose-kong.yml up -d kong
```

## Testing with API gateway
* http://127.0.0.1
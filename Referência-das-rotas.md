get / (Home)

post /admin/login (entrada do administrador)

get /util/jwt/validate (testa validação de token JWT)

get /util/jwt/generate-key (gera uma chave privada de token JWT)

get /util/jwt/generate-token (gera um token JWT)

As seguintes rotas requerem autenticação:

put /admin/:id (modifica um administrador pelo identificador)

get /admin (Lista totos os administradores)

post /admin (adiciona novo administrador)

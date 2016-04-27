Welcome to the SpringAuthentication!


*application.yml
*custom:
  header:
    authorization:
      name: ...
      value: ...
  authorization:
      token:
        header: ...
      secret: ...
      expiration: 30000

*1.You can define custom headers with custom value
*2.Custom secret key used at encoding
Welcome to the SpringAuthentication!


1 application.yml
2 custom:
  header:
    authorization:
      name: ...
      value: ...
  authorization:
      token:
        header: ...
      secret: ...
      expiration: 30000

3 1.You can define custom headers with custom value
4 2.Custom secret key used at encoding
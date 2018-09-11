#### Docker Compose

An easy method to deploy japonicus to a remote server like AWS is to use docker.
First you build your gekko docker image, then just run this from japonicus source directory:


`$sudo env JARGS="-gc --strat=NEO" docker-compose up`

Alternatively, add this to gekko docker-compose file.
```yml
  japonicus:
    build: relative-path-from-gekko-to-the-japonicus-repo/
    volumes:
      - ./volumes/gekko-japonicus:/usr/src/app/output
    links:
      - gekko
    ports:
      - 5000:5000
```





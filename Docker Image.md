#### Docker Compose

You can include japonicus to gekko image by adding the following snippet to gekkos docker-compose file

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

and by setting the `GekkoURLs` config to the container gekko name
```python
# Settings.py
'GekkoURLs': ['http://gekko:3000']
```

japonicus will choose a random item of the list to fetch candles and scansets.


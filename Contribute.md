Development

When developing a protocol.yml it's practical to have this environment file or setting these variables manually in your terminal:

.env
```env
FLASK_ENV=development
FLASK_RUN_EXTRA_FILES="protocol.yml"
```

With this `flask run` will watch for file changes in your python code and restart the server automatically. Correspondingly for client side code you can use `npm run watch` to watch for file changes.
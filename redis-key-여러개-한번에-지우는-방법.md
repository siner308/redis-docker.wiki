```bash
redis-cli --scan --pattern "some-keyword-with-wildcard-*" | xargs -L 100 redis-cli DEL
```
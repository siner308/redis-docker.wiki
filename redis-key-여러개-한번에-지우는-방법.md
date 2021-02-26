```bash
redis-cli --scan --pattern "some-keyword-with-wildcard-*" | xargs -L 100 redis-cli DEL
```

참고자료 : [https://stackoverflow.com/a/23399125/9906215](https://stackoverflow.com/a/23399125/9906215)
# Smart旅行 Wiki


### Test GitHub Actions Locally (macOS)

This command is for `backend CI/CD`

1. Install act

```sh
brew install act
```

2. Run act 

```sh
act --env-file ./backend/.env --container-architecture linux/amd64
```

Create `npmrc` at the root of the project directory.
```
registry=https://npm.pkg.github.com/OWNER
```

Create Personal Access Token. See [here](https://docs.github.com/ja/github/authenticating-to-github/creating-a-personal-access-token).

You can chose `repo` and `read:packages` as scopes.

add your token in `~/.npmrc`.
```
echo "//npm.pkg.github.com/:_authToken=TOKEN" >> ~/.npmrc
```
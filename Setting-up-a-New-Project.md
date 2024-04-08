## Resources

- [MDN's guide on server-side programming with express](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs)

## Setups

### Node
```bash
# Install nvm:
# https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating
nvm install lts
npm init

node --version > .nvmrc
echo "engine-strict=true" > .npmrc
# Add the engine versions to package.json:
"engines": {
  "npm": "a.b.c",
  "node": "x.y.z"
}
```

### Adding Dependencies

```bash
npm install --save-exact [--save-dev] <package name>
```

### Git Ignore

```bash
node_modules
```

### Formatting & Linting

```bash
# Prettier to enforce formatting rules
# ESlint for code-quality rules
# https://prettier.io/docs/en/comparison.html
npm install --save-exact --save-dev prettier eslint
```


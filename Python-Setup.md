- Install [pyenv](https://github.com/pyenv/pyenv#basic-github-checkout) to manage python versions.
- Then install [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv) like this and restart your shell:
```
git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv
exec "$SHELL"
```

`$BEWO_ENV` can have any name except `bewo`.

```
pyenv global 3.6.0
BEWO_ENV=bear_words_across
pyenv virtualenv $BEWO_ENV
pyenv local $BEWO_ENV
pip install zappa awscli
pip install flask flask-blogging
```

If you're copying this project to your own AWS account, go back to [the wiki](https://github.com/thejohnhoffer/bewo/wiki)

Otherwise, go back to [the readme](https://github.com/thejohnhoffer/bewo#development)
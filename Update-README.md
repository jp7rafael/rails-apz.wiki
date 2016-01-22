## Update README

O readme é a primeira imagem de seu projeto. É importante mante-lo atualizado pois ele ajudará as pessoas a entenderem e utilizarem seu projeto.

##### Use Markdown

```bash
mv README.rdoc README.md
```

Readme.md é o arquivo que o Github mostrará na página inicial do projeto. Ele utiliza a linguagem markdown para sua construção.

```bash
nano README.md
```

```md
# Rails Apz

#### The guide to build a Rails app from a to z.

[![Build Status](https://travis-ci.org/jp7internet/rails-apz.svg?branch=master)](https://travis-ci.org/jp7internet/rails-apz)
[![Code Climate](https://codeclimate.com/github/jp7internet/rails-apz/badges/gpa.svg)](https://codeclimate.com/github/jp7internet/rails-apz)
[![Test Coverage](https://codeclimate.com/github/jp7internet/rails-apz/badges/coverage.svg)](https://codeclimate.com/github/jp7internet/rails-apz/coverage)

* Live Demo: https://rails-apz.herokuapp.com
* Step-by-Step Guide: https://github.com/jp7internet/rails-apz/wiki
* Screenshots: https://github.com/jp7internet/rails-apz/wiki/Screenshots
```

##### Add README to Git

```bash
git add .
git commit -m "Change readme"
git push
```

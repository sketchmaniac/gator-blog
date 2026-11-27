# Gator

Gator is a command-line RSS feed aggregator written in Go. It stores feeds and posts in PostgreSQL and lets users follow feeds and browse their posts.

## Prerequisites

You’ll need:

- [Go](https://go.dev/doc/install) installed.
- PostgreSQL installed and running.
- [Goose](https://github.com/pressly/goose) available to apply database migrations.

Check that Go and PostgreSQL are available:

```sh
go version
psql --version
# gator-blog

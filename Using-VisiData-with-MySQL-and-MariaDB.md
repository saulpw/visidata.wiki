# Prerequisites

You either need a working MySQL / MariaDB installation or at least the `libmysqlclient-dev` package (Ubuntu; name might be different on other platforms) on your machine.

# Installation

Add the `mysqlclient` Python module to your setup or virtual environment, resp.:

```sh
pip install mysqlclient
```

# Usage

The syntax is straight-forward, the connection URL should be self-explanatory:

```sh
vd 'mysql://username:password@host.domain:port/database'
```

# Example

```sh
vd 'mysql://mysql:xxx@localhost:3306/information_schema'
```

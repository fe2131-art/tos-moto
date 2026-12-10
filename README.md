# Moto for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Moto](https://github.com/getmoto/moto)
— mock AWS APIs for testing — for
TerraMaster NAS devices running TOS 7.0+.

Single container with no external database.
Point your AWS SDK/CLI endpoint here with
dummy credentials; the dashboard is at
`/moto-api/`. Mocked resources live in memory
only and are lost on restart or reset. This
is not real AWS: never put real data or real
AWS credentials in. There is no
authentication: anyone who can reach the port
can call the mocked APIs and reset all state.
Packaged from the official Docker Hub image,
`motoserver/moto:5.2.7` (amd64 + arm64).

## License

Moto is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: the interface is plain HTTP, so use
it only on a trusted LAN and never expose it
to the internet. The first download is about
107 MB.

## Package contents

The submitted package
(`moto-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `moto-fe2131art.lang`
and `moto-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.

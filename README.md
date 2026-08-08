# beego_docker_image

Imágenes de Docker para desarrollar con [beego](https://github.com/beego/beego) y su CLI `bee`.

Nota: el framework se movió de `github.com/astaxie/beego` a `github.com/beego/beego`; la v2 usa
el module path `github.com/beego/beego/v2` y el CLI `github.com/beego/bee/v2`. La documentación
oficial (`beego.me`, `beego.vip`) está caída; el espejo vigente es
https://doc.meoying.com/en-US/beego/developing/ y su fuente https://github.com/beego/beego-doc.

## Tags

| Tag | Dockerfile | Go | bee | beego |
| --- | --- | --- | --- | --- |
| `latest` | `Dockerfile` | 1.15 | 1.11.0 | v1 (`github.com/astaxie/beego`) |
| `v2` | `Dockerfile` | 1.15 | 2.0.2 | v2 |
| `v2-go1.26` | `Dockerfile.beego2` | 1.26 | 2.3.0 | v2.3.10 |

`latest` y `v2` se mantienen sin cambios para los proyectos existentes. Para desarrollo nuevo
usa `v2-go1.26`.

## Uso

```sh
docker run --rm -it -p 8080:8080 -v "$PWD:/app" botom/beego:v2-go1.26 bash
bee new demo && cd demo && bee run
```

## Build

```sh
docker build -f Dockerfile.beego2 -t botom/beego:v2-go1.26 .
```

Las versiones de `bee`, `beego` y `lib/pq` se pueden sobreescribir con `--build-arg`
(`BEE_VERSION`, `BEEGO_VERSION`, `PQ_VERSION`).

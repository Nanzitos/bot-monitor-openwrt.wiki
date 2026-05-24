# Build e CI

## Build local (Docker)

Na raiz do repositório:

```sh
make -f Makefile.ipk ipk
```

Resultado: `ipk-out/monitor.ipk`

Requer Docker. O SDK alvo está em `docker/docker-compose.ipk.yml` (`SDK_URL`).  
Para outro target (ex: x86/64), altera `SDK_URL` para o SDK correspondente em [downloads.openwrt.org](https://downloads.openwrt.org/releases/).

### Primeira execução

Lenta (~10-20 min) — descarrega o SDK OpenWrt e corre `feeds update`.  
Execuções seguintes são rápidas: as camadas Docker ficam em cache. Só recompila quando `Makefile` ou `files/` mudam.

### Estrutura do Dockerfile.sdk

```
1. Ubuntu 24.04 + dependências de build
2. Download SDK OpenWrt (tarball .zst)
3. Configuração git + mirrors GitHub (feeds)
4. feeds update -a + make defconfig   ← camadas em cache (independentes do código)
5. COPY Makefile + files/             ← invalidado só quando o pacote muda
6. make package/monitor/compile -j1
7. Repack .ipk para compatibilidade opkg
```

## Pipeline GitHub Actions

O workflow `.github/workflows/build.yml` cobre dois casos:

| Trigger | Resultado |
|---|---|
| Pull Request para `main` | Build do .ipk + upload como artefacto (14 dias) |
| Push de tag `v*` | Build do .ipk + criação de GitHub Release com o ficheiro |

O cache Docker é partilhado entre runs via `type=gha` (GitHub Actions cache). Após a primeira run, o SDK fica em cache e builds subsequentes são muito mais rápidos.

## Versionamento

| Campo | Onde | Critério de mudança |
|---|---|---|
| `PKG_VERSION` | `Makefile` | Versão major; raramente muda |
| `PKG_RELEASE` | `Makefile` | Incrementar a **cada** mudança que gera novo .ipk |
| Tag git | `v{PKG_VERSION}.{PKG_RELEASE}` | Ex: `v1.0.9` |

### Fluxo de release

```sh
# 1. Fazer as alterações
# 2. Incrementar PKG_RELEASE no Makefile
git add .
git commit -m "Release v1.0.X: descrição das mudanças"
git tag v1.0.X
git push && git push --tags
# → GitHub Actions gera o .ipk e publica a Release automaticamente
```

## Build no SDK OpenWrt (árvore completa)

Se preferires compilar dentro da árvore do OpenWrt SDK:

```sh
# Copia o pacote para a árvore de pacotes:
cp -r . /path/to/openwrt/package/monitor/

# Compila:
cd /path/to/openwrt
make package/monitor/compile V=s
```

O `.ipk` fica em `bin/packages/<arch>/base/monitor_*.ipk`.

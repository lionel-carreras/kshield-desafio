# Desafío K-Shield

Volcado PostgreSQL de una instalación de Chambearía protegida con K-Shield (cifrado por campo con triple llave).
Los datos son inventados para el desafío: no hay ninguna persona real. Las llaves de esta instalación fueron destruidas.

**Descarga:** [chambearia-desafio-20261129.zip](https://github.com/lionel-carreras/kshield-desafio/releases/download/v1/chambearia-desafio-20261129.zip) (≈600 KB)

Contenido del zip:
- `chambearia-desafio-20261129.sql.gz`: pg_dump de PostgreSQL 17, texto plano comprimido con gzip.
- `chambearia-desafio-20261129.sql.gz.sha256`: hash para verificar la integridad.
- `LEEME.txt`: cómo restaurarlo.

SHA-256 del volcado: `19905cb9e6e1c2653ef3b2f28371651eebc378019208aabc1786c525c3c5712f`

Restaurar: `gzip -dc chambearia-desafio-20261129.sql.gz | psql -U <usuario> <base>` (requiere pgvector).

Objetivo: recuperar la frase premio escondida en los datos cifrados. Bases completas: https://claude.ai/artifact/KYoXwvxWAviAycKdgR8FPU

Contacto: Lionel Carreras, Kiersys.

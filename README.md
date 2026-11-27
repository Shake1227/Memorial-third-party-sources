# Memorial third-party sources

## English

This repository contains only the sources and licenses of the open-source libraries bundled in the Memorial JAR (Memorial for Forge / Memorial for Fabric). It does not contain the source of Memorial itself. Each Memorial release has a tag with the same version number.

| Path | Contents |
| --- | --- |
| `maven/` | The published source JAR and POM of each bundled library, in the bundled version |
| `complete/` | The complete source archives of MySQL Connector/J 9.5.0, Trove 3.1.0 and OkHttp 5.4.0 (including the Public Suffix List data) |
| `source-manifest.json` | The bundled versions and the download URL and SHA-256 of each complete source archive |
| `RELOCATIONS.txt` | The libraries whose package names were changed in the JAR, with the old and new names |
| `licenses/` | The original LICENSE, NOTICE and similar files of each library |
| `THIRD-PARTY-NOTICES.md` | The list of bundled libraries and their licenses |

MySQL Connector/J and SQLite JDBC are included unchanged as nested JARs under `memorial-libs/` in the Memorial JAR. To use a modified version, replace the JAR there.

To use a modified Trove (LGPL-2.1-or-later), build Trove from the sources in `complete/`, rename `gnu.trove` to `shake1227.memorial.shaded.trove` as listed in `RELOCATIONS.txt`, and replace the classes under `shake1227/memorial/shaded/trove/` in the Memorial JAR.

## 日本語

このリポジトリには、MemorialのJar（Memorial for Forge / Memorial for Fabric）に同梱しているオープンソースのライブラリのソースとライセンスだけが入っています。Memorial本体のソースは含みません。Memorialの各リリースと同じ番号のタグがあります。

| パス | 内容 |
| --- | --- |
| `maven/` | 同梱している各ライブラリの、同じ版の公開ソースJarとPOM |
| `complete/` | MySQL Connector/J 9.5.0、Trove 3.1.0、OkHttp 5.4.0の完全なソースアーカイブ（Public Suffix Listの元データを含みます） |
| `source-manifest.json` | 同梱ライブラリの版と、完全なソースの取得元URL・SHA-256 |
| `RELOCATIONS.txt` | Jarの中でパッケージ名を変えたライブラリと、変更前後の名前 |
| `licenses/` | 各ライブラリの元のLICENSE・NOTICEなど |
| `THIRD-PARTY-NOTICES.md` | 同梱ライブラリの一覧とライセンス |

MySQL Connector/JとSQLite JDBCは、MemorialのJarの`memorial-libs/`に変更せずに入っています。変更したものを使う場合は、そこにあるJarを入れ替えてください。

Trove（LGPL-2.1-or-later）を変更したものを使う場合は、`complete/`のソースからTroveをビルドし、`RELOCATIONS.txt`のとおりに`gnu.trove`を`shake1227.memorial.shaded.trove`へ変えてから、MemorialのJarの`shake1227/memorial/shaded/trove/`のクラスと入れ替えてください。

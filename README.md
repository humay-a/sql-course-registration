# Tələbələrin kurslara qeydiyyatı - Fərdi SQL layihəsi

- **Ad, Soyad:** Humay Ehmedova
- **Telebe ID:** M2026200719
- **DBMS:** PostgreSQL

## Fayllar
| Fayl | Məzmun |
|---|---|
| normalization.pdf | Hissə 1 - Normallaşdırma |
| er_diagram.png | Hissə 2 - ER diaqramı |
| schema.sql | Hissə 3 - CREATE TABLE |
| data.sql | Hissə 4 - INSERT |
| queries.sql | Hissə 5 - Q1-Q12 |

## Necə işlətmək
Boş verilənlər bazasında ardıcıllıqla:
```
psql -d mydb -f schema.sql
psql -d mydb -f data.sql
psql -d mydb -f queries.sql
```

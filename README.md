# Pandas + SQL (SQLite)

Estudos práticos de integração entre **Pandas** e **SQL** usando SQLite: carregar um CSV em banco de dados, manipular tabelas e consultar os dados de volta para DataFrames.

## O que o script demonstra

- Carga de `BD_DATA.CSV` em uma tabela SQLite com `DataFrame.to_sql()`
- Criação e remoção de tabelas (`CREATE TABLE` / `DROP TABLE`)
- Inserção de registros (`INSERT`)
- Consultas com `SELECT` e filtros `WHERE`, incluindo leitura via `pd.read_sql()`
- Atualização e exclusão de registros (`UPDATE` / `DELETE`)

## Tecnologias

- Python
- Pandas
- SQLite (`sqlite3`)

## Como executar

```bash
pip install pandas
python sql.py
```

O script usa os arquivos `BD_DATA.CSV` e o banco `web.db` incluídos no repositório.

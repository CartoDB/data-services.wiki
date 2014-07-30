## admin0 synonym names 

```sql
CREATE INDEX idx_admin0_synonyms_name ON admin0_synonyms (lower(regexp_replace(name, '\W+', '')))
```

## ne_admin0_v3

```sql
create index idx_ne_admin0_v3_a3 on ne_admin0_v3 (adm0_a3)
```
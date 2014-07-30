## admin0 synonym names 

```sql
CREATE INDEX idx_admin0_synonyms_name ON admin0_synonyms (lower(regexp_replace(name, '\W+', '')))
```
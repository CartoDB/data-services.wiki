# Indexes

### Synonyms tables 

```sql
CREATE INDEX idx_admin0_synonyms_name_ ON admin0_synonyms (name_);
CREATE INDEX idx_admin0_synonyms_rank ON admin0_synonyms (rank);
CREATE INDEX idx_admin1_synonyms_name_ ON admin1_synonyms (name_);
CREATE INDEX idx_admin1_synonyms_rank ON admin1_synonyms (rank);
```

### admin0 & admin1 identifier

```sql
create index idx_ne_admin0_v3_a3 on ne_admin0_v3 (adm0_a3)
```

# Triggers

trigger used to automatically populate name_ column in synonym tables

```sql
CREATE TRIGGER admin0_synonyms_name_update
BEFORE INSERT OR UPDATE OF name ON admin0_synonyms 
  FOR EACH ROW EXECUTE PROCEDURE alpha_numeric_identifiers()

CREATE TRIGGER admin1_synonyms_name_update
BEFORE INSERT OR UPDATE OF name ON admin1_synonyms 
  FOR EACH ROW EXECUTE PROCEDURE alpha_numeric_identifiers()

CREATE OR REPLACE FUNCTION alpha_numeric_identifiers() RETURNS trigger AS $alpha_numeric_identifiers$
    BEGIN
        NEW.name_ := lower(regexp_replace(NEW.name, '[^A-z\u00C0-\u00ff]+', '', 'g'));
        RETURN NEW;
    END;
$alpha_numeric_identifiers$ LANGUAGE plpgsql;
```
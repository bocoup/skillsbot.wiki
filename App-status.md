Assuming you're connected to the Bocoup VPN:

### Get number of active teams

Production database:

```bash
(export $(ssh nest.bocoup.com cat /mnt/secrets/rds-bocoup-db/{connection,db/skillsbot}) && psql $PGNAME -A -t -c "SELECT COUNT(*) FROM slack_team WHERE is_active = true;")
```

### Get list of active teams / names 

Production database:

```bash
(export $(ssh nest.bocoup.com cat /mnt/secrets/rds-bocoup-db/{connection,db/skillsbot}) && psql $PGNAME -P pager=off -c "SELECT id,slack_id,json_extract_path_text(oauth_payload::json,'team_name') AS name FROM slack_team WHERE is_active = true ORDER BY name;")
```

Your dev database:

```bash
(export $(<.env) && psql $PGNAME -P pager=off -c "SELECT id,slack_id,json_extract_path_text(oauth_payload::json,'team_name') AS name FROM slack_team WHERE is_active = true ORDER BY name;")
```
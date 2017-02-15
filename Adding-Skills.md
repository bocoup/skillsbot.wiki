Ensure you are on office wifi or VPN, then

```
(export $(ssh nest.bocoup.com cat /mnt/secrets/rds-bocoup-db/{connection,db/skillsbot}) && psql)
```
At the `skillsbot=>` prompt, run
```
select * from skill_category;
```
to print out a list of categories; then, with the "id" of the category for the skill you want to add, run
```
insert into skill (name,description,skill_category_id) values ('Skill Name', 'Description of skill', id);
```
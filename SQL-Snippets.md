# Snippet #1
Add missing bans to the table adkats_bans and update them if they are expired.

```SQL
INSERT IGNORE INTO adkats_bans (player_id, latest_record_id, ban_startTime, ban_endTime)
SELECT 
	records.target_id, 
	records.record_id, 
	records.record_time, 
	DATE_ADD(records.record_time, INTERVAL (records.command_numeric * 60) SECOND) AS 'endDate'
FROM 
	adkats_records_main records
LEFT JOIN 
	adkats_bans bans 
		ON records.target_id = bans.player_id
WHERE records.command_numeric > 0
AND records.command_action IN (7,8)
AND records.target_id IS NOT NULL
AND records.record_id = (
	SELECT
		MAX(record_id) 
	FROM 
		adkats_records_main records2 
	WHERE records2.command_action IN (7,8) 
	AND records2.target_id = records.target_id
);

UPDATE `adkats_bans` 
SET 
    `ban_status` = 'Expired'
WHERE
    `ban_endTime` <= UTC_TIMESTAMP();

```

# Snippet #2
If you are running the [BFAdminCP](https://github.com/Prophet731/BFAdminCP) and are missing users roles in the assigned_roles table run this query to fix it.

```SQL
INSERT INTO assigned_roles (user_id, role_id)
SELECT DISTINCT id, 7 AS 'role_id'
FROM users 
WHERE NOT EXISTS (SELECT user_id FROM assigned_roles WHERE users.id = assigned_roles.user_id)
```

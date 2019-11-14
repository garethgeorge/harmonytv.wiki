# Media Statistics Queries
This page provides a list of useful queries to examine your media library

 * check server usage statistics
```sql
SELECT users.username, media.name, user_resume_watching.last_played
FROM user_resume_watching 
JOIN media ON media.mediaid = user_resume_watching.mediaid 
JOIN users ON users.userid = user_resume_watching.userid 
ORDER BY last_played DESC;
```
 * get the space being used by each mediafile 
```sql
SELECT name, pg_size_pretty(size::bigint) AS item_size FROM (
    SELECT name, json_extract_path_text(metadata, 'stream_size_bytes') as size FROM media
) AS media_data
WHERE size IS NOT NULL
ORDER BY size::bigint DESC;
```
 * get total space used by each of your media libraries
```sql
SELECT libraryname, COUNT(*) AS item_count, pg_size_pretty(SUM(size)) AS total_space_used, pg_size_pretty(AVG(size)) AS avg_file_size FROM (
    SELECT libraryid, mediaid, name, json_extract_path_text(metadata, 'stream_size_bytes')::bigint as size FROM media
) AS media_data
JOIN libraries ON media_data.libraryid = libraries.libraryid
WHERE size IS NOT NULL
GROUP BY libraries.libraryid, libraries.libraryname;
```
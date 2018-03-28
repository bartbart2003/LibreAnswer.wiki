# LibreAnswer Tables Structure
**Example table list** in a database used by a LibreAnswer server can be:
 - packlist
 - pack_geography
 - pack_tech

The first table (*packlist*) is used by LibreAnswer for storing question packs list and details about each question pack (like name, display name, difficulty, ...). This table should be present on every LibreAnswer server.  
The next tables (those that start with the *pack_* prefix) contain questions from question packs (1 table=1 pack). For example, *pack_geography* contains questions for the pack with the packname 'geography'. These tables are created automatically when importing question packs from the admin panel.
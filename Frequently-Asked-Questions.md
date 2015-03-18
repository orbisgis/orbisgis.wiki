**(H2GIS) My workspace folder is large, how to reduce the size ?**

Your query may produce large temporary tables. In order to resize your database file you can call the following SQL request:
```sql
SHUTDOWN DEFRAG;
```

**There is missing windows or features when I start OrbisGIS**

Some cached libraries may be in conflict. Launch safemode shortcut just one time in order to to clean the cached libraries and configurations. You will loose all downloaded plugins.
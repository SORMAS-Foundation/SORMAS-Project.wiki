### Problem
You need to add a new field to an entity that should be pre-filled with data. This field is needed for both the web and the mobile app.

### Solution
We try to keep synchronization activity as low as possible, so as long no information that is exclusively available to the web backend is needed, the best approach is to execute the SQL script that populates the field with data in both databases. In this case, it is **not** necessary to manually set the change date of any entities.
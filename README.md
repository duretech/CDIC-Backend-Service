# CDIC-Backend-Service

Backend for CDIC: DHIS2 **2.40.2** with the custom **`dhis-dure`** module. The CDIC frontend (`cdicui`) calls it at `http://<host>/service/api/`.

This guide sets up a local DHIS2 server with the CDIC blank database.

## Contents of this repository

| Path | What it is |
| --- | --- |
| `DHIS2.40/` | Java source: DHIS2 core modules + `dhis-dure` (custom CDIC APIs) |
| `DHIS2.40/dhis-dure/dhis.conf.secrets.example` | `dure.*` settings that must go into `dhis.conf` |
| `blankDB.rar` | Empty CDIC database (`staging_blankDB.sql`, plain SQL dump from PostgreSQL 16) |
| `DHIS2.40.zip`, `service.zip` | Prebuilt source and web app packages. Download them from the **Releases** page (open the latest release, download the files under Assets) |
| `service/` | Exploded `service` web app (ignored by git) |

## 1. Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| JDK | 11 (17 also works) | Set `JAVA_HOME` |
| Maven | 3.8+ | Only needed to build from source |
| PostgreSQL | 16 (13+ works) | With the **PostGIS** extension installed |
| Apache Tomcat | 9.x | Not Tomcat 10+: DHIS2 2.40 uses `javax.servlet` |
| 7-Zip or WinRAR | any | To extract `blankDB.rar` |
| RAM | 8 GB+ | DHIS2 needs 2–4 GB heap |

On Windows, install PostGIS with the PostgreSQL **Stack Builder** (Spatial Extensions). On Ubuntu: `sudo apt install postgresql-16 postgresql-16-postgis-3`.

## 2. Create the database

The dump's objects are owned by the `postgres` role and use the `postgis`, `pg_trgm`, `btree_gin` and `tablefunc` extensions.

1. Extract the dump:

   ```powershell
   & "C:\Program Files\7-Zip\7z.exe" e blankDB.rar -oC:\dhis2\db
   ```

   This gives `C:\dhis2\db\staging_blankDB.sql` (about 630 MB).

2. Create an empty database and the extensions:

   ```powershell
   psql -U postgres -c "CREATE DATABASE cdic_dhis2 ENCODING 'UTF8';"
   psql -U postgres -d cdic_dhis2 -c "CREATE EXTENSION IF NOT EXISTS postgis; CREATE EXTENSION IF NOT EXISTS pg_trgm; CREATE EXTENSION IF NOT EXISTS btree_gin; CREATE EXTENSION IF NOT EXISTS tablefunc;"
   ```

3. Restore the dump (takes several minutes):

   ```powershell
   psql -U postgres -d cdic_dhis2 -f C:\dhis2\db\staging_blankDB.sql
   ```

You can use another database user, but it must own the restored objects. The simplest local setup is to connect as `postgres`.

## 3. Create the DHIS2 home folder and `dhis.conf`

DHIS2 reads its settings from `dhis.conf` in the **DHIS2 home** folder.

1. Create a folder, for example `C:\dhis2\home` (Linux: `/opt/dhis2`).
2. Create `dhis.conf` in it:

   ```properties
   # Database
   connection.dialect = org.hibernate.dialect.PostgreSQLDialect
   connection.driver_class = org.postgresql.Driver
   connection.url = jdbc:postgresql://localhost:5432/cdic_dhis2
   connection.username = postgres
   connection.password = <your postgres password>

   # Local server
   server.base_url = http://localhost:8080/service
   server.https = off
   
   # ...
   ```


## 3a. Set the AES key and IV in source

`EncryptionUtil.java` ships with placeholders. Login and encrypted API calls fail until you replace them, and the values must be the same as the CDIC frontend (registry).

The file is the same in the git checkout and inside `DHIS2.40.zip`:

`DHIS2.40/dhis-dure/src/main/java/org/hisp/dhis/dure/utility/EncryptionUtil.java`

1. Open that file in the git checkout, or in the extracted `DHIS2.40.zip`.
2. Replace the placeholders on lines 15 and 16:

   | Constant | Placeholder | Replace with |
   | --- | --- | --- |
   | `SECRET_KEY` | `YOUR_AES_KEY_16B` | The AES key from the frontend registry. 16, 24, or 32 characters. |
   | `INIT_VECTOR` | `YOUR_AES_IV_16CH` | The AES IV from the frontend registry. Exactly 16 characters. |

   ```java
   private static final String SECRET_KEY = "your key"; // 16, 24, or 32 characters
   private static final String INIT_VECTOR = "your iv";  // 16 characters
   ```

3. Use the same key and the same IV as the frontend registry. If they differ, the frontend cannot decrypt backend responses and login fails.
4. Replace the placeholder text itself. `YOUR_AES_KEY_16B` and `YOUR_AES_IV_16CH` are not real secrets. Do not leave them in the file, and do not wrap the real key or IV in angle brackets.
5. Do this before **Option B: build from source**. A build done with the placeholders still in the file bakes them into `dhis-dure`. The prebuilt `service.zip` does not pick up this edit.

   After you set or change the key or IV, build the `dhis-dure` JAR and replace it in your service `WEB-INF/lib` folder:

   ```bash
   cd DHIS2.40
   mvn clean install -DskipTests -pl dhis-dure
   ```

   Copy `DHIS2.40/dhis-dure/target/dhis-dure-2.40.2.jar` into `<tomcat>/webapps/service/WEB-INF/lib/`, replacing the existing `dhis-dure` JAR, then restart Tomcat. Do this again whenever you change the key. A full source build (**Option B**), done after this edit, already includes the new key in the WAR.
6. Do not commit the real key or IV.

## 4. Get the web app

Choose one.

### Option A: use the prebuilt package (fastest)

Download `service.zip` from the latest release and extract it. You get a `service` folder with `WEB-INF/`, `META-INF/` and the bundled DHIS2 apps.

### Option B: build from source

From `DHIS2.40/`, using Git Bash or Linux:

```bash
cd DHIS2.40
./build.sh
```

`build.sh` runs `mvn clean install -DskipTests` for the core modules (including `dhis-dure`), then for `dhis-web`. The WAR is written to:

```
DHIS2.40/dhis-web/dhis-web-portal/target/dhis.war
```

The first build downloads many dependencies and can take 15–30 minutes.

## 5. Run on Tomcat

The frontend expects the context path **`/service`**.

1. Deploy the app as `service`:
   - Option A: copy the extracted `service` folder to `<tomcat>/webapps/service`.
   - Option B: copy `dhis.war` to `<tomcat>/webapps/service.war`.
2. Point Tomcat at the DHIS2 home folder and give it memory. Create `<tomcat>/bin/setenv.bat` (Windows):

   ```bat
   set JAVA_OPTS=-Ddhis2.home=C:\dhis2\home -Xms2g -Xmx4g
   ```

   or `<tomcat>/bin/setenv.sh` (Linux):

   ```bash
   export JAVA_OPTS="-Ddhis2.home=/opt/dhis2 -Xms2g -Xmx4g"
   ```

3. Start Tomcat (`bin\startup.bat` or `bin/startup.sh`) and watch `logs/catalina` and `C:\dhis2\home\logs\dhis.log`.
4. Open <http://localhost:8080/service>. The first start runs database migrations and can take several minutes.
5. Sign in with an existing user from the blank database (ask the team for the admin credentials).

Check that the API is up:

```powershell
curl.exe -u <username>:<password> http://localhost:8080/service/api/me
```

## 6. Alternative: embedded Jetty (development)

For quick backend development without Tomcat (Git Bash or Linux):

```bash
cd DHIS2.40
./run-api.sh -d /c/dhis2/home -p 9090
```

This builds the source and serves DHIS2 at `http://localhost:9090` (no `/service` prefix). Add `-s` to skip compiling. Set `server.base_url = http://localhost:9090` in `dhis.conf` when using this mode.

## 7. Connect the CDIC frontend

In `cdicui/public/runtime-config.json`, point the frontend at the local backend:

```json
{
  "baseUrl": "http://localhost:8080/",
  "apiServiceKey": "http://localhost:8080/service/api/",
  "apiSurveyKey": "http://localhost:8080/service/"
}
```

Then run `npm start` in `cdicui`. If the browser blocks requests (CORS), add `http://localhost:3000` to the CORS allowlist in DHIS2 (**System Settings → Access → CORS allowlist**).

## 8. Rebuilding only `dhis-dure`

After changing code in `DHIS2.40/dhis-dure`:

```bash
cd DHIS2.40
mvn clean install -DskipTests -pl dhis-dure
mvn clean install -DskipTests -f dhis-web/pom.xml
```

Then redeploy the new WAR. For an exploded deployment, you can instead copy `dhis-dure/target/dhis-dure-2.40.2.jar` into `webapps/service/WEB-INF/lib/`, replacing the old one, and restart Tomcat. Use this same JAR copy after you change `SECRET_KEY` or `INIT_VECTOR` in `EncryptionUtil.java` (see step 5 in [Set the AES key and IV in source](#3a-set-the-aes-key-and-iv-in-source)).

## 9. FHIR libraries

For FHIR changes, copy these JARs from the `service.zip` on the latest release into your service `WEB-INF/lib` folder (`<tomcat>/webapps/service/WEB-INF/lib/`), then restart Tomcat:

- `hapi-fhir-base-6.4.3.jar`
- `hapi-fhir-structures-r4-6.4.3.jar`
- `org.hl7.fhir.r4-6.4.3.jar`
- `org.hl7.fhir.utilities-6.4.3.jar`

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `dhis.conf ... does not exist` | `-Ddhis2.home` or `DHIS2_HOME` points to the wrong folder |
| `type "geometry" does not exist` during restore | PostGIS is not installed or not created in the database |
| `role "..." does not exist` during restore | Connect as `postgres`, or create the missing role first |
| `Missing required setting 'dure...' in dhis.conf` | Add that key from `dhis.conf.secrets.example` |
| `OutOfMemoryError` / very slow start | Raise `-Xmx` to 4 GB or more |
| 404 at `/service` | The app was deployed under a different name; it must be `webapps/service` or `service.war` |
| Tomcat fails with `javax.servlet` errors | You are on Tomcat 10+; use Tomcat 9 |
| Frontend login fails but `/api/me` works | `dure.encryption.key` / `iv` do not match the frontend values |
| Login fails after a source build, or encrypted calls return garbage | `SECRET_KEY` / `INIT_VECTOR` in `EncryptionUtil.java` are still `YOUR_AES_KEY_16B` / `YOUR_AES_IV_16CH`, or they do not match the frontend registry. Replace them, build the `dhis-dure` JAR, copy it into `webapps/service/WEB-INF/lib/`, and restart Tomcat. |

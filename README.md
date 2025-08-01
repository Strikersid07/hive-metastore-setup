# Hive Metastore Setup (v3.1.3)

This repository contains the essential configuration and scripts to run the Hive Standalone Metastore (v3.1.3) with PostgreSQL support.

## ❗ Note

Due to GitHub file size limits, the following JARs have been removed:
- hive-standalone-metastore-3.1.3.jar
- lib/hive-exec-3.1.3.jar
- lib/hive-common-3.1.3.jar
- lib/postgresql-42.7.3.jar

Please manually download or place these in their respective locations.

## ✅ Structure

```
hive-metastore-setup/
└── hive-3.1.3/
    ├── bin/
    ├── conf/
    ├── lib/
    └── ...
```

## 🛠️ Usage

Make sure to update `conf/hive-site.xml` with proper JDBC and metastore settings. Then start the metastore using:

```bash
bin/schematool -initSchema -dbType postgres
bin/hive --service metastore
```

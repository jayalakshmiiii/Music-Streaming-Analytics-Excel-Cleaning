# Music Streaming Analytics — Excel Cleaning

## The Dataset
It is a music streaming dataset with **53,910 rows** across **6 tables** from **Jan 1, 2024 to Dec 30, 2025**:

- **`fact_listens`:** Every song play, including how many seconds were listened and whether the song was skipped, completed, or played for the first time.
- **`dim_date` :** Calendar info like date, year, month, and day of the week.
- **`dim_user` :** Listener info like age group, gender, signup date, and subscription type.
- **`dim_track`:** Song info like track name, artist, album, genre, release year, and song length in seconds.
- **`dim_device` :** Device type, operating system, and app version.
- **`dim_geo` :** Country, region, and city.

## Excel Cleaning
- Brought all 6 CSV files into Excel using Power Query and put each one on its own sheet.
- Fixed column types (numbers as whole numbers, dates as dates, text as text) and cleaned up extra spaces in text columns.
- Checked `listen_seconds` against song length (`duration_sec`) and added `listen_duration_status` to mark the rows that went slightly over song length as `"Over duration"` (and the rest as `"Normal"`), then removed the extra `duration_sec` column.

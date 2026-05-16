# Music Playlist Database Management System (SQL)

## Overview

A relational database project that designs and implements a Music Playlist Management System using SQL and Microsoft Access. The project demonstrates database design principles including entity relationships, junction tables for many-to-many relationships, and complex SQL queries with JOINs, aggregations, and sorting.

## Key Concepts

- Relational database design with normalized tables
- INNER JOIN operations across multiple tables
- Many-to-many relationships via junction tables
- Aggregate functions (COUNT, GROUP BY) for data summarization
- Query optimization and result sorting

## Database Schema

The system manages the following entities:

| Table | Purpose |
|-------|---------|
| **Songs** | Song metadata (title, artist, genre ID) |
| **Genres** | Genre categories (Hip-Hop, R&B, Electronic, etc.) |
| **Playlists** | Named playlists |
| **Tracks** | Links songs to playlists (playlist-song relationship) |
| **PartyTypes** | Event categories (Gen Y, Gen Z, Gen Alpha) |
| **PartyTypeSongs** | Junction table for songs ↔ party types (many-to-many) |

## SQL Queries Demonstrated

### Q1: Songs by Genre
```sql
SELECT s.SongTitle, s.Artist, g.Genre
FROM Songs s
INNER JOIN Genres g ON s.GenreID = g.GenreID
ORDER BY g.Genre, s.Artist;
```

### Q2: Playlist Track Count (Aggregation)
```sql
SELECT p.PlaylistName, COUNT(t.SongID) AS TotalTracks
FROM Playlists p
INNER JOIN Tracks t ON p.PlaylistID = t.PlaylistID
GROUP BY p.PlaylistName
ORDER BY TotalTracks DESC;
```

### Q3: Songs by Party Type (Double JOIN via Junction Table)
```sql
SELECT s.SongTitle, s.Artist, pt.PartyType
FROM Songs s
INNER JOIN PartyTypeSongs pts ON s.SongID = pts.SongID
INNER JOIN PartyTypes pt ON pts.PartyTypeID = pt.PartyTypeID
ORDER BY pt.PartyType, s.Artist;
```

## Sample Data

| SongTitle | Artist | Genre |
|-----------|--------|-------|
| Work It | Missy Elliott | Hip-Hop |
| In Da Club | 50 Cent | Hip-Hop |
| Closer | Ne-Yo | R&B |
| Umbrella | Rihanna | R&B |
| Blinding Lights | The Weeknd | Gen Z |

## Tools & Technologies

- **Microsoft Access** — database creation and management
- **SQL** — query design (JOINs, aggregations, subqueries)
- **HTML/CSS** — query diagram documentation

## Files

| File | Description |
|------|-------------|
| `AnHsiuHsuehDBProj.accdb` | Microsoft Access database file |
| `SQL_Query_Diagrams_Notion.html` | Interactive SQL query documentation with diagrams |
| `AnHsiuHsuehDBProj.pptx` | Project presentation |
| `AnHsiuHsuehDBProj.docx` | Written report |
| `MusicPlaylist_DBProject.docx` | Project documentation |

## Course

ISM6359 — Data Mining | Seattle Pacific University

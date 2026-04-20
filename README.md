# Chinook Database Analysis

A data analysis project exploring the [Chinook](https://github.com/lerocha/chinook-database) music store database using Python, SQLite, Pandas, and Matplotlib — all inside a Jupyter Notebook.

**Project:** [roadmap.sh/projects/querying-sql-python](https://roadmap.sh/projects/querying-sql-python)

---

## Dataset

**File:** `ChinookData.json`

The Chinook dataset represents a fictional digital music store. It contains 11 tables covering artists, albums, tracks, customers, invoices, employees, and playlists.

| Table | Rows | Description |
|-------|------|-------------|
| Artist | 275 | Music artists |
| Album | 347 | Albums linked to artists |
| Track | 3,503 | Songs with genre, media type, price |
| Genre | 25 | Music genres |
| MediaType | 5 | File formats (MP3, AAC, etc.) |
| Employee | 8 | Store staff with hierarchy |
| Customer | 59 | Customers worldwide |
| Invoice | 412 | Purchase records |
| InvoiceLine | 2,240 | Individual items per invoice |
| Playlist | 18 | Curated playlists |
| PlaylistTrack | 8,715 | Track-to-playlist assignments |

---

## Database Schema & Relationships

```
Artist ──< Album ──< Track >── Genre
                      │
                      └──── MediaType

Track >──── PlaylistTrack ──── Playlist  (many-to-many)
Track ──< InvoiceLine >── Invoice ──< Customer ──< Employee
                                                      │
                                         Employee.ReportsTo (self-referential)
```

---

## Project Structure

```
Roadmap.sh/
├── ChinookData.json          # Source dataset (JSON format)
├── Chinook Database.ipynb    # Main analysis notebook
└── README.md
```

---

## Notebook Walkthrough

### 1. Load the Dataset
Reads `ChinookData.json` with UTF-8 encoding and parses it into a Python dictionary keyed by table name.

### 2. Explore the Schema
- Prints all tables with row counts and column names
- Lists all foreign key relationships between tables
- Displays one sample row per table

### 3. SQL Analysis (via in-memory SQLite)
Loads the JSON data into an in-memory SQLite database and answers three business questions:

**Q1 — Which are the 10 best-selling tracks?**
```sql
SELECT t.Name, ar.Name AS Artist, SUM(il.Quantity) AS UnitsSold
FROM InvoiceLine il
JOIN Track t   ON il.TrackId  = t.TrackId
JOIN Album a   ON t.AlbumId   = a.AlbumId
JOIN Artist ar ON a.ArtistId  = ar.ArtistId
GROUP BY t.TrackId
ORDER BY UnitsSold DESC
LIMIT 10
```

**Q2 — Which country generates the most revenue?**
```sql
SELECT BillingCountry, ROUND(SUM(Total), 2) AS Revenue
FROM Invoice
GROUP BY BillingCountry
ORDER BY Revenue DESC
```

**Q3 — Who is the top-performing sales employee?**
```sql
SELECT e.FirstName || ' ' || e.LastName AS Employee,
       COUNT(i.InvoiceId) AS TotalSales,
       ROUND(SUM(i.Total), 2) AS TotalRevenue
FROM Employee e
JOIN Customer c ON c.SupportRepId = e.EmployeeId
JOIN Invoice  i ON i.CustomerId   = c.CustomerId
GROUP BY e.EmployeeId
ORDER BY TotalRevenue DESC
```

### 4. Pandas DataFrames
Query results are loaded into Pandas DataFrames using `pd.read_sql_query()` for easy inspection and manipulation.

### 5. Visualizations
Three bar charts rendered with Matplotlib:
- **Horizontal bar** — Top 10 best-selling tracks
- **Vertical bar** — Revenue by country (Top 10)
- **Vertical bar** — Total revenue per sales employee

---

## Key Findings

| Question | Answer |
|----------|--------|
| Top country by revenue | USA ($523.06) |
| Top sales employee | Jane Peacock (146 sales, $833.04) |
| Best-selling tracks | Multiple tracks tied at 2 units sold |

---

## Requirements

```
python >= 3.8
pandas
matplotlib
jupyter
```

Install dependencies:
```bash
pip install pandas matplotlib notebook
```

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Elly-su/Chinook-database-roadmap.sh.git
   ```
2. Open the notebook:
   ```bash
   jupyter notebook "Chinook Database.ipynb"
   ```
3. Run all cells from top to bottom (`Kernel → Restart & Run All`)

---

## Tools Used

- **Python** — data loading and processing
- **SQLite (in-memory)** — SQL query execution
- **Pandas** — tabular data manipulation
- **Matplotlib** — data visualization
- **Jupyter Notebook** — interactive analysis environment

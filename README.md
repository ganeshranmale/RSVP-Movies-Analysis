# RSVP-Movies-Analysis
This SQL case study analyzes IMDb movie data using MySQL. It includes queries on genres, ratings, actors, directors, production companies, box office earnings, and trends, using joins, aggregations, subqueries, and window functions.

Here’s a README draft you can use for the GitHub repository:

# IMDb Movie Data Analysis

A MySQL case study exploring IMDb movie data through questions about genres, ratings, cast, directors, production companies, and box office performance. The project uses SQL queries to summarize the data and identify patterns across movies.

## Project contents

- `RSVP_Movies_Solved.sql` — solutions to the case study’s analysis questions, organized into segments.
- IMDb tables queried include `movie`, `genre`, `ratings`, `names`, `director_mapping`, and `role_mapping`.

## Analysis highlights

The queries cover:

- Movie counts, release dates, and missing values
- Genre distribution and average movie duration
- Ratings, votes, and highly rated movies
- Directors, actors, and actresses
- Production companies and worldwide gross income
- Thriller movie categories
- Running totals, moving averages, and yearly rankings

## SQL concepts used

- Joins and subqueries
- Aggregations with `GROUP BY` and `HAVING`
- Conditional logic with `CASE`
- Ranking and window functions
- Date and text filtering

## Requirements

- MySQL
- The IMDb case study database loaded locally, with the tables referenced in the SQL file

## How to use

1. Set up the IMDb case study database in MySQL.
2. Open `RSVP_Movies_Solved.sql` in a MySQL client.
3. Run the queries by segment, or run the full script after confirming the database name matches your setup.

The script begins with `USE imdb;`. Update that line if your database uses a different name.


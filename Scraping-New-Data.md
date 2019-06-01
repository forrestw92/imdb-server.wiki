# Adding New Data

If you wish to store more imdb data then you will need to edit a few files.

Table `Movies` contain columns `name,poster,thumbnail,year,movieID`

Table `MovieData` contain columns `storyline,taglines,genres,releaseDate,runtime,movieID,rating,ratingCount,mpaaRating`

Table `Movies` does not need to be edited only `MovieData` table

## Adding Columns

Take a look at a movie page from imdb and find any information you would like to add extra.

Add any new columns inside `/migrations/20190531004842-create-movie-data.js` and `/models/moviedata.js`

After adding new columns you need to scrape the data from each movie.

## Adding Methods To Scraper

Navigate to `/Scraper/index.js`

Inside this file is where we gather all data from the imdb page.

1. Add column name to `this.data`
2. Create function to get data at bottom of file
   - Dont forget to pass `$`
3. Pass binded function to `this.funcs` inside `constructor()`

## Deconstructing

Now all we have todo is get the new data from the scrape function.

Navigate to `/routes/movie/add/index.js`

1. Deconstruct object on `scraper.scrape()` call
2. Add new objects to `MovieData.create()`

## UPDATE TABLE

To update `MovieData` table you will need to execute

```sql
DELETE FROM `SequelizeMeta` WHERE name = '20190531004842-create-movie-data.js'
```

Then

```
sequelize db:migrate
```

To create a recycleView first you need to know what data you're using. For this project the data is already known. There are two classes of data: _MovieCategory_ and _Movie_. _MovieCategory_ represents the genre of movie and _Movie_ represents the name of the movie. 

Movie.java
`

    private String movieName;

    public Movie(String movieName) {
        this.movieName = movieName;
    }

    public String getMovieName() {
        return movieName;
    }

    public void setMovieName(String movieName) {
        this.movieName = movieName;
    }
`

MovieCategory.java
`

    private String categoryName;
    // list of all movies with current genre of movie
    private List<Movie> movies = null;

    public MovieCategory(String categoryName, List<Movie> movies) {
        this.categoryName = categoryName;
        this.movies = movies;
    }

    public String getCategoryName() {
        return categoryName;
    }

    public void setCategoryName(String categoryName) {
        this.categoryName = categoryName;
    }

    public List<Movie> getMovies() {
        return movies;
    }

    public void setMovies(List<Movie> movies) {
        this.movies = movies;
    }`



### Why do we have a movie list in MovieCategory class ?
Movie genre is the parent data of movie. Imagine this as an ERA model of our database where one movie genre can have M movies and one movie can have N genres (categories). You can then show two types of lists:

**Movie as parent:**

Murder on the Orient Express
* crime
* drama
* mystery

The matrix 
* action
* sci-fi


**Genre (category) of movie as parent:**

crime
* Murder on the Orient Express

sci-fi
* The matrix
* Aliens

action
* The matrix


What type of list you'll show in recycleview depends on you, but in this project we used the second type of list, which is the reason why we have a list of movies in MovieCategory class. Inside the adapter, the list of movies is used to add rows one by one in the recycleview data list. 
To see the result of the project, see home page.

@English check: [LisacPisac](https://github.com/LisacPisac)
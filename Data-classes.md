To create recycleview first you need to know what data are you using. For this project data is already known. There are two classes of data: _MovieCategory_ and _Movie_. _MovieCategory_ represents genre of movie and _Movie_ represents one movie with his name. 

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
    }
`

**Why we have movie list in MovieCategory class ? **
Movie genre is the parent data of movie. Imagine this as ERA model of database where one movie genre can have M movies and one movie can have N genre (categories). You can then show two type of list:

Movie as parent:

Murder on the Orient Express
* crime
* drama
* mystery
The matrix 
* action
* sci-fi

Genre (category) of movie as parent:

crime
* Murder on the Orient Express
sci-fi
* The matrix
* Aliens
action
* The matrix

When you show data in the list, do you want to show list of movies where on click shows genre of clicked, or you want list of genres where on click shows list of movies? That depends on you, but in this project we used second type of list. To see what is results of project, see home page.

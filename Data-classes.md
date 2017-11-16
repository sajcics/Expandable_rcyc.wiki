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
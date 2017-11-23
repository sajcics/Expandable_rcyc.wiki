In the previous code ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Adapter-to-display-data-in-list)), we saw that we are missing one part of our functionality (`parent.setOnClickListener(...))`. Now, we will implement the logic to expand and collapse the sublist contains a list of movies belonging to the clicked movie category.

We have two new function: _addInFrontOf(int position, List<Movie> movies)_ and _removeFrom(int position, int numOfMovies)_. In the section [Adapter to display list](https://github.com/sajcics/Expandable_rcyc/wiki/Adapter-to-display-data-in-list) we talked about the `ArrayList<Object>` which can store the data of MovieCategory data structure and Movie data structure. With first function _addInFrontOf()_ we will forward position of movie category that is stored in array _dataOfTheList_ then for every movie (that movie category contains) add in array _dataOfTheList_. Why ? Because _dataOfTheList_ represents data that will display in RecycleView list that you will see on the screen of your phone. To collapse sublist of movies of movie category, we need to remove Movie object from _dataOfTheList_.

    public void addInFrontOf(int position, List<Movie> movies){
        for(int i = 0; i < movies.size(); i++)
            dataOfTheList.add(position+i+1, movies.get(i));
    }

    public void removeFrom(int position, int numOfMovies){
        for(int i = 0; i < numOfMovies; i++)
            dataOfTheList.remove(position+1);
    }

To use this functions, we need to call them depends on parent activation (is displaying on the screen of phone). To check activation we use _parent.isActivated()_ that will return false or true. To remind you, parent represents row of RecycleView list. If parent is not displaying on the screen then forward current position of row to function _addInFrontOf(position, movies)_ with list of movies that movie category have. Otherwise call function _removeFrom(position, movie.size())_ and forward current position of row that is clicked and size of movies that represents size of sublist.


        if (holder instanceof ParentViewHolder) {
            ((TextView) parent.findViewById(R.id.tvMovieCategory)).setText(((MovieCategory) dataOfTheList.get(position)).getCategoryName().toString());

            parent.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    List<Movie> movies = ((MovieCategory) dataOfTheList.get(position)).getMovies();
                    if(parent.isActivated()) {
                        ((ImageView) parent.findViewById(R.id.ivMovieCategoryExpand)).setImageResource(R.drawable.left_arrow);
                        removeFrom(position, movies.size());
                    } else {
                        ((ImageView) parent.findViewById(R.id.ivMovieCategoryExpand)).setImageResource(R.drawable.down_arrow);
                        addInFrontOf(position, movies);
                    }
                    parent.setActivated(!parent.isActivated());
                    notifyDataSetChanged();
                }
            });
        } else {
            ((TextView) parent.findViewById(R.id.tvMovieName)).setText(((Movie) dataOfTheList.get(position)).getMovieName());
        }


@English check: [LisacPisac](https://github.com/LisacPisac)
The purpose of this project, which has been created for the purposes of the university course 'Software Analysis and Design', is to serve as a tutorial on how to create an recyclerView element whose items are expandable, IE. clicking reveals additional information about the item. Clicking once more on the same item "collapses" the information.

![Result of project](https://s33.postimg.org/xyzr86f5r/Screenshot_from_2017-11-16_11-26-16.png)

The project structure is explained with the following list:

_MainActivity.java_ (Activity class)
- shows the recycleView list with movie categories

_Movie.java_ (Data class)
- stores data of movies, for example the name of the movie, year ... ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Data-classes))

_MovieCategory.java_ (Data class)
- stores data about the movie category and the list of movies ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Data-classes))

_ChildViewHolder.java_ and _ParentViewHolder.java_ (ViewHolder for recyclerView)
- represents holders for recycleView items ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/ViewHolders-for-recycleview))

_MovieAdapter.java_ (Recycleview adapter)
- every recycleView has an adapter wherewith we decide which layout will have an item and what it's behavior for each required listener will be ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Adapter-and-ClickListener-on-every-parent-item-in-list))
Click [here](https://github.com/sajcics/Expandable_rcyc/wiki/ClickListener-to-expand-and-collapse) to see how the expand and collapse behaviour is implemented.

Each of the classes is fully described in next pages...



@English check: [LisacPisac](https://github.com/LisacPisac)
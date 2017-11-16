The purpose of this project is for course 'Software Analysis and Design' where is needed to create recycleview that have expandable items. The recycleView shows list of movie categories and for every click on category expand list of movies and collapse if already expanded (or active on layout).

![Result of project](https://s33.postimg.org/xyzr86f5r/Screenshot_from_2017-11-16_11-26-16.png)

_MainActivity.java_ (Activity class)
- shows recycleview list with movie categories

_Movie.java_ (Data class)
- stores data of movie, for example name of movie, year ... ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Data-classes))

_MovieCategory.java_ (Data class)
- stores data of category name and list of movies ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Data-classes))

_ChildViewHolder.java_ and _ParentViewHolder.java_ (ViewHolder for recycleview)
- represents holders for recycleview items ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/ViewHolders-for-recycleview))

_MovieAdapter.java_ (Recycleview adapter)
- every recycleview have adapter where with adapter decides as developers which layout will have item and what is their behavior on click or other touch listeners ([Read more](https://github.com/sajcics/Expandable_rcyc/wiki/Adapter-and-ClickListener-on-every-parent-item-in-list))
How expand and collapse is implemented read [here](https://github.com/sajcics/Expandable_rcyc/wiki/ClickListener-to-expand-and-collapse).

Each of class is fully described in next pages...
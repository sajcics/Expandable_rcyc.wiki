Android official site define ViewHolder as: 
> A ViewHolder describes an item view and metadata about its place within the RecyclerView.

**What that even mean?**

For example, below we have xml that represents our design of next picture. That row represents row of recycleview what will have name of each category. Imageview is a left arrow that will be changed on down arrow when item is clicked. Every xml component will have id attribute because we'll use it in ViewHolder (in our case ParentViewHolder). I will remind you that every component that you want to work with, you have to initialize id with some name. When ever you need that component you call it with function getViewById().

![item of recycleview](https://s33.postimg.org/xdfdq4epr/Screenshot_from_2017-11-16_11-44-10.png)


<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="horizontal" android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="15dp">

    <TextView
        android:id="@+id/tvMovieCategory"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Category example"
        android:layout_weight="1"/>

    <ImageView
        android:id="@+id/ivMovieCategoryExpand"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/left_arrow"
        />
</LinearLayout>


Note that in every ViewHolder that you create for some adapter, you do not have to call all references of views (components) that you use in xml of row. Simply, you can call it in recycleview adapter!

_ParentViewHolder.java_


    public ParentViewHolder(View itemView) {
        super(itemView);
    }


Next, need to define our sublist viewHolder that is the same as _ParentViewHolder.java_ because we call references of views in recycleview adapter. His xml is shown below class code.

_ChildViewHolder.java_


    public ChildViewHolder(View itemView) {
        super(itemView);
    }


Xml of row sublists (list of movies for clicked genre) is:
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical" android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <TextView
        android:id="@+id/tvMovieName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Movie name"
        android:layout_marginTop="15dp"
        android:layout_marginLeft="72dp"/>
</LinearLayout>

In the end, when adapter will be created, next picture shows which type of row viewHolder will be in recycleview list.

![types of viewholders](https://s33.postimg.org/7ylg6x2tr/23619168_874340496054324_1215635629_n.png)


**But why we have ParentViewHolder and ChildViewHolder when they the same?**

That answer is hiding in adapter logic. 


@English check: [LisacPisac](https://github.com/LisacPisac)
What is an "adapter" anyway?
The official Android documentation states:
> Adapters provide a binding from an app-specific data set to views that are displayed within a RecyclerView.

Simply put, adapters enable you to add data describing a list to a specific view of the recycleView list. To do that you have to have:
- a viewHolder that will hold references on xml views (to display data)
- data

First class extends RecyclerView.Adapter<RecyclerView.ViewHolder> and iherits three methods: 
- _onBindViewHolder(), _getItemCount()_ and _onCreateViewHolder()_. The method _onCreateViewHolder()_ uses an LayoutInflater to inflate the layout for each row of our list
- _onBindViewHolder()_ works directly to views of xml 
- _getItemCount()_ gets size of our data for list. 

`
    ArrayList<Object> dataOfTheList = null;

    public MovieAdapter(ArrayList<Object> data) {
        dataOfTheList = data; //data that is received is all data of MovieCategory data structure
    }

    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
    //there are two types of ViewHolder: ParentViewHolder and ChildViewHolder which are needed for 
    //onBindViewHolder, who will decide which row we want to show
    //viewType == 1 -> row that represents movie category
    //viewType == 0 -> row that represents movie as sublist of movie category (in our case, displays only movie 
    //name)
        if (viewType == 1) {
            View v = LayoutInflater.from(parent.getContext()).inflate(R.layout.parent_movie_category, parent, false);
            return new ParentViewHolder(v);
        } else {
            View v = LayoutInflater.from(parent.getContext()).inflate(R.layout.child_movies, parent, false);
            return new ChildViewHolder(v);
        }
    }

    @Override
    public void onBindViewHolder(final RecyclerView.ViewHolder holder, final int position) {
        final View parent = holder.itemView;

    //depending on ViewHolder type, the adapter can ask for references of views. If one viewHolder belonged to both //ParentViewHolder and ChildViewHolder and the current ViewHolder does not containt a view which we have 
    //requested via the function 'findViewById()', then the app will cause a NullPointerException
        if (holder instanceof ParentViewHolder) {
            ((TextView) parent.findViewById(R.id.tvMovieCategory)).setText(((MovieCategory) dataOfTheList.get(position)).getCategoryName().toString());

            parent.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View view) {
                    // to do something... explained later
                }
            });
        } else {
            ((TextView) parent.findViewById(R.id.tvMovieName)).setText(((Movie) dataOfTheList.get(position)).getMovieName());
        }
    }

    @Override
    public int getItemCount() { 
     //if array is not initialized then return 0 (display nothing), otherwise call onBindViewHolder N time depends 
     //on size of data which is dataOfTheList.size()
        if (dataOfTheList != null)
            return dataOfTheList.size();
        else return 0;
    }

   @Override
    public int getItemViewType(int position) {
    //depending on the position of data in our list (which is a collection of MovieCategory and Movie) examine
    //their data structure with 'instanceof'
        if (dataOfTheList.get(position) instanceof MovieCategory) return 1;
        else return 0;
    }


**Why `ArrayList<Object>` ?**

Our list has to hold two types of viewholders: _ParentViewHolder_ and _ChildViewHolder_. Each viewHolder has different types of data. _ParentViewHolder_ has to have _MovieCategory_ data structure and _ChildViewHolder_ need _Movie_ data structure. To ensure that two different data structure are on the same list, we use _Object_ as the data structure to store them both.



**Why have two same ViewHolders ?**

Adapter has to differentiate between two rows : one row that represents movie category and a second row that represents the movie name (as a sublist of movie category). The only way to differentiate these two rows is by viewType and ViewHolder. Before _onCreateViewHolder()_ is called, the adapter calls _getItemViewType()_ and checks every record of data to see if it is an instance of MovieCategory or Movie. In case of a MovieCategory we return a 1 which compared in _onCreateViewHolder()_ and returns _ParentViewHolder_, otherwise we return 0 that represents the _Movie_ data structure and in _onCreateViewHolder()_ returns ChildViewHolder class. 

**What could happen if we have one ViewHolder for ParentViewHolder and ChildViewHolder?**
What might potentially happen is you get a NullPointerException for 'findViewById()' if we ask for a view that is not in the xml of our current layout. For example if the current row is MovieCategory and we ask for a reference of a view that is in the Movie layout.
 

> If you have a simple list (not expandable) then you need only one ViewHolder and _getItemViewType()_ is not necessary. 


@English check: [LisacPisac](https://github.com/LisacPisac)
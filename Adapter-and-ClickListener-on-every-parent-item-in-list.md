What is adapter anyway ? 
On Android Official site, definition is:
> Adapters provide a binding from an app-specific data set to views that are displayed within a RecyclerView.

Simply, adapter enables you to add data of list to specific view of recycleview list. To do that you have to have:
- viewHolder that will hold references on xml views
- data

First class extends RecyclerView.Adapter<RecyclerView.ViewHolder> to inhering three methods: _onBindViewHolder()_ , _getItemCount()_ and _onCreateViewHolder()_. Method onCreateViewHolder()_ use LayoutInflater to inflate layout for each row of list, _onBindViewHolder()_ works directly to views of xml and _getItemCount()_ gets size of our data for list. 


    ArrayList<Object> dataOfTheList = null;

    public MovieAdapter(ArrayList<Object> data) {
        dataOfTheList = data; //data that is received is all data of MovieCategory data structure
    }

    @Override
    public RecyclerView.ViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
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
     //if array is not initialize then return 0 (display nothing) otherwise call onBindViewHolder N time depends 
     //on size of data which is dataOfTheList.size()
        if (dataOfTheList != null)
            return dataOfTheList.size();
        else return 0;
    }


**Why `ArrayList<Object>` ?**

List have to hold two types of viewholder: _ParentViewHolder_ and _ChildViewHolder_. Each viewHolder have different types of data. _ParentViewHolder_ have to have _MovieCategory_ data structure and _ChildViewHolder_ Movie data structure. To ensure that two different data structure is on list, we have Object as data structure to store them both.



**Why have two the same ViewHolders ?**

Adapter have to differ two rows : one row that represents movie category and second row represents movie name (sublist of movie categoriy). Only way to differ two rows is by viewType and ViewHolder. Before _onCreateViewHolder()_ is called, adapter calls _getItemViewType()_ and check every record of data, is it instance of MovieCategory or Movie. If is MovieCategory then returns 1 which compared in _onCreateViewHolder()_ and returns _ParentViewHolder_, otherwise return 0 that represent _Movie_ data structure and in _onCreateViewHolder()_ returns ChildViewHolder class. 
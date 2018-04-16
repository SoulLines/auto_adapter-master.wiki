 first ,welcome to my android wheel for recyclerView  txs!  please start
## baseAutoAdapter
    

    public void setData(List<T> data){
        this.mData = data;
        //初始化
        mItemDelegateManager = new ItemDelegateManager<>();
    }


    @Override
    public AutoViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {

        int itemViewLayoutId = mItemDelegateManager.getItemViewLayoutId(viewType);
        AutoViewHolder holder = new AutoViewHolder(inflater.inflate(itemViewLayoutId,parent,false));
        holder.setContext(mContext);

        initClick(holder,parent,viewType);
        return holder;
    }

    private void initClick(final AutoViewHolder holder, ViewGroup parent, int viewType) {
        holder.getRootView().setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                int position = holder.getAdapterPosition();
                listener.clickEvent(v,position,holder);
            }
        });
    }

    /**
     *
     * @param position
     * @return
     */
    @Override
    public int getItemViewType(int position) {
        if (isUseDelegate()){
            return mItemDelegateManager.getItemViewType(mData.get(position),position);
        }
        return super.getItemViewType(position);
    }

    public boolean isUseDelegate(){
        return  mItemDelegateManager.getCount() > 0;
    }

    @Override
    public void onBindViewHolder(AutoViewHolder holder, int position) {
        //use delegate  y/n?
            convert(holder,mData.get(position));

    }

    /**
     * holder与网络的交互  泛型在子类指定  然后进行定制化的实现
     * @param holder
     * @param t
     */
    protected void convert(AutoViewHolder holder, T t){
        //simple adapter  logic
        mItemDelegateManager.convert(holder,t,holder.getAdapterPosition());
    }


    @Override
    public int getItemCount() {
        return mData.size();
    };


    /**---------------------------------------------------------------------------------------------------------------------------------------*/

    public OnItemClickListener listener;

    /**
     * 在RecyclerView中没有暴露点击item的点击API  这里自己实现
     * @param listener
     */
    public void setOnItemClickListener(OnItemClickListener listener){
        this.listener = listener;
    }


    public interface OnItemClickListener{
        void clickEvent(View v ,int position,AutoViewHolder holder);
    }


    public void addDelegate(IitemDelegate<T> delegate){
        mItemDelegateManager.addDelegate(delegate);
    }


    public void addDelegate(int ViewType,IitemDelegate<T> delegate){
        mItemDelegateManager.addDelegate(ViewType,delegate);
    }
## AutoViewHolder
    public AutoViewHolder(View itemView) {
        super(itemView);
        this.itemView = itemView;
    }

    public void setContext(Context mContext) {
        this.mContext = mContext;
    }


    public View getRootView(){
        return itemView;
    };


    public <T extends View>T getView(int resId){
        View tarView = itemView.findViewById(resId);
        return (T)tarView;
    }


    /**
     * 设置text -- content
     * @param viewId
     * @param text
     * @return
     */
    public AutoViewHolder setText(int viewId, String text)
    {
        TextView tv = getView(viewId);
        tv.setText(text);
        return this;
    }
...others for  set  text/img...  api  
## DelegateManager
   
    //model
    @Override
    public IDelegateManager<T> addDelegate(IitemDelegate<T> item) {
        int viewType = spArr.size() - 1;
        if (spArr.get(viewType) == null && item != null){
            spArr.put(viewType,item);
            viewType++;
        }else {
            putThrow("this delegate is already create or  params is null ");
        }

        return this;
    }

    @Override
    public IDelegateManager<T> addDelegate(int ViewType, IitemDelegate<T> item) {
        if (spArr.get(ViewType) == null && item != null){
            spArr.put(ViewType,item);
        }else {
            putThrow("this delegate is already create or  params is null ");
        }
        return this;
    }


    @Override
    public IDelegateManager<T> addAllDelegate(SparseArrayCompat<IitemDelegate<T>> itemList) {
        for (int i = 0; i < itemList.size(); i++) {
            if (spArr.get(itemList.keyAt(i)) != null || itemList.valueAt(i) == null){
                putThrow("this delegate is already create or  params is null ");
            }else {
                spArr.put(itemList.keyAt(i),itemList.valueAt(i));
            }

        }
        return this;
    }

    @Override
    public IDelegateManager<T> addAllDelegate(SparseArray<IitemDelegate<T>> itemList) {
        for (int i = 0; i < itemList.size(); i++) {
            if (spArr.get(itemList.keyAt(i)) != null || itemList.valueAt(i) == null){
                putThrow("this delegate is already create or  params is null ");
            }else {
                spArr.put(itemList.keyAt(i),itemList.valueAt(i));
            }

        }
        return this;
    }

    @Override
    public IDelegateManager<T> addAllDelegate(List<IitemDelegate<T>> itemList) {
        int viewType = spArr.size() - 1;
        for (int i = 0; i < itemList.size(); i++) {
            if (spArr.get(viewType) != null || itemList.get(i) == null){
                putThrow("this delegate is already create or  params is null ");
            }else {
                spArr.put(viewType,itemList.get(i));
            }

        }
        return this;
    }

    @Override
    public IDelegateManager<T> addAllDelegate(IitemDelegate<T>[] itemList) {
        int viewType = spArr.size() - 1;
        for (int i = 0; i < itemList.length - 1; i++) {
            if (spArr.get(viewType) != null || itemList[i] == null){
                putThrow("this delegate is already create or  params is null ");
            }else {
                spArr.put(viewType,itemList[i]);
            }

        }
        return this;
    }

    @Override
    public IDelegateManager<T> addAllDelegate(HashMap<Integer, IitemDelegate<T>> itemList) {
        Set<Integer> integers = itemList.keySet();
        Iterator<Integer> iterator = integers.iterator();
        if (iterator.hasNext()){
            int key = iterator.next();
            IitemDelegate<T> tIitemDelegate = itemList.get(key);
            spArr.put(key,tIitemDelegate);
        }

        return this;
    }

    @Override
    public IDelegateManager<T> removeDelegate(int ViewType) {
        spArr.remove(ViewType);
        return this;
    }
## Delegate
this model  is for itemtype
    boolean isViewType(T itemBean);

    boolean isViewType(T itemBean,int position);

    int getItemLayoutId();



    void convert(AutoViewHolder holder,T itemBean,int position);

any programmer must be  impletement it....
ok   let's  to try
please start!


- A simple way to create recycler adapter without create ViewHolder and RecyclerAdapter class.
- # Features
1. No ViewHolder any more
1. No Reflection
1. Fluent & simple API
1. Multi-typeable adapter
1. Auto DiffUtils
1. Auto LoadMore

```kotlin
private var isEnableLodeMore = true
private lateinit var adapter : RecyclerAdapter

override fun onViewCreated(view : View, savedInstanceState : Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    setContentView(R.layout.activity_main)

    rcyList.layoutManager = GridLayoutManager(mContext, 2)
    (rcyList.layoutManager as GridLayoutManager).spanSizeLookup = object : GridLayoutManager.SpanSizeLookup() {
        override fun getSpanSize(position : Int) : Int =
            if (adapter.getItemViewType(position) == RecyclerAdapter.TYPE_LOAD_MORE ||
                adapter.getItemViewType(position) == RecyclerAdapter.TYPE_EMPTY_VIEW) 2 else 1
    }

    val productView = mContext.inflate(R.layout.layout_empty_recycler_list)
    adapter = RecyclerAdapter.create()
        .registerBinding<ShopProductsBean, RecyclerItemProductBinding>(R.layout.recycler_item_product) { position, item, binding ->
        }
        //.enableDiff()
        .enableLoadMore(false, object : RecyclerMoreLoader(mContext, false, object : SimpleLoadMoreViewCreator(mContext) {
        }) {
            override fun onLoadMore(handler : Handler?) { }
            override fun hasMore() : Boolean = isEnableLodeMore
        })
        .enableEmptyError(object: RecyclerEmptyErrorLoader(mContext, object: SimpleEmptyErrorViewCreator(mContext) {
            override fun createEmptyView() : View = productView
        }){ })
        .attachTo(rcyList)
    rcyList.adapter = adapter
}
```
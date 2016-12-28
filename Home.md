Welcome to the SuperSwipeRefreshLayout wiki!
**RecyclerView add head and foot when pull.**

 mRefreshSrl.setHeaderView(createHeaderView());// add headerView
 mRefreshSrl.setFooterView(createFooterView());

我们要给该view手动添加两个view.

SuperSwipeRefreshLayout.OnPullRefreshListener;
SuperSwipeRefreshLayout.OnPushLoadMoreListener 实现接口完成手动滑动的交互

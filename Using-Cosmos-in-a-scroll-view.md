There is one nuance to be aware of if you are using Cosmos in a scrollview or a table view.

After the user started scrolling, the scrollview does not pass touches to its subviews and CosmosView does not receive them. This may result in not receiving callbacks `didFinishTouchingCosmos` and `didTouchCosmos` when the scrollview is being scrolled.

The issue can be fixed by disabling *Cancellable Content Touches* for the scroll view. This has a side effect, unfortunately. If you start interacting with CosmosView you can not longer scroll until you finish changing the rating.

![Cosmos in a scroll view cancellable content touches](https://github.com/marketplacer/Cosmos/raw/master/graphics/Screenshots/cosmos_in_scroll_view_cancellable_content_touches.png)
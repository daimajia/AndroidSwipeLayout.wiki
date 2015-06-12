### What?

`SwipeAdapter` is a serials of helper class to save your time. It can help you to save and restore `SwipeLayout` status (OPEN | CLOSE) in `ListView`, `GridView` etc.

### Why?

As you know when you want to use `ListView`, `GridView`, you need an [`Adapter`](http://developer.android.com/reference/android/widget/Adapter.html) to provide data for `ListView`, `GridView`. 

While, there is a problem. How to restore the `SwipeLayout` status (OPEN | CLOSE) when user scolling ? For making `SwipeLayout` easy to use, I made a serials of `SwipeAdapter`.

- [BaseSwipeAdapter](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/adapters/BaseSwipeAdapter.java)
- [ArraySwipeAdapter](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/adapters/ArraySwipeAdapter.java)
- [CursorSwipeAdapter](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/adapters/CursorSwipeAdapter.java)
- [SimpleCursorSwipeAdapter](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/adapters/SimpleCursorSwipeAdapter.java)

### BaseSwipeAdapter usage

Remember:

- [`BaseSwipeAdapter`](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/adapters/BaseSwipeAdapter.java) is extended from [`BaseAdapter`](http://developer.android.com/reference/android/widget/BaseAdapter.html).

However, it's a little bit different from `BaseAdapter`. You don't need to override `getView()` method, there are 3 new methods you need to override. 

```java
//return the `SwipeLayout` resource id in your listview | gridview item layout.
public abstract int getSwipeLayoutResourceId(int position);

//render a new item layout.
public abstract View generateView(int position, ViewGroup parent);

/*fill values to your item layout returned from `generateView`.
  The position param here is passed from the BaseAdapter's 'getView()*/
public abstract void fillValues(int position, View convertView);
```

The `SwipeAdapter` will automatically maintain the `convertView`.  You can check out the [source code](https://github.com/daimajia/AndroidSwipeLayout/blob/master/library/src/main/java/com/daimajia/swipe/SwipeAdapter.java#L38-L64) to have a deeper understanding.

### Example:

[R.id.grid_item](https://github.com/daimajia/AndroidSwipeLayout/blob/master/demo/src/main/res/layout/grid_item.xml)

[R.id.swipe](https://github.com/daimajia/AndroidSwipeLayout/blob/master/demo/src/main/res/layout/grid_item.xml#L5)

> ATTENTION: Never bind listeners or fill values in `generateView`. Just generate the view and do everything else in `fillValues` (e.g using your holder class)
See issues [#14](https://github.com/daimajia/AndroidSwipeLayout/issues/14) and [#17](https://github.com/daimajia/AndroidSwipeLayout/issues/17)

```java
public class GridViewAdapter extends BaseSwipeAdapter {

    private Context mContext;

    public GridViewAdapter(Context mContext) {
        this.mContext = mContext;
    }

    @Override
    public int getSwipeLayoutResourceId(int position) {
        return R.id.swipe;
    }
    
    //ATTENTION: Never bind listener or fill values in generateView.
    //           You have to do that in fillValues method.
    @Override
    public View generateView(int position, ViewGroup parent) {
        return LayoutInflater.from(mContext).inflate(R.layout.grid_item, null);
    }

    @Override
    public void fillValues(int position, View convertView) {
        TextView t = (TextView)convertView.findViewById(R.id.position);
        t.setText((position + 1 )+".");
    }

    @Override
    public int getCount() {
        return 50;
    }

    @Override
    public Object getItem(int position) {
        return null;
    }

    @Override
    public long getItemId(int position) {
        return position;
    }
}
```

[Example](https://github.com/daimajia/AndroidSwipeLayout/blob/master/demo/src/main/java/com/daimajia/swipedemo/adapter/ListViewAdapter.java)

### ArraySwipeAdapter, CursorSwipeAdapter, SimpleCursorAdapter usage

These three adapters are just like [`ArrayAdapter<T>`](http://developer.android.com/reference/android/widget/ArrayAdapter.html), [`CursorAdapter`](http://developer.android.com/reference/android/widget/CursorAdapter.html), [`SimpleCursorAdapter`](http://developer.android.com/reference/android/widget/SimpleCursorAdapter.html)

All of these 3 classes are introduced after v1.1.5, need to be override one method:

```java
//return the SwipeLayout resource id in the layout.
public int getSwipeLayoutResourceId(int position);
```

[Example](https://github.com/daimajia/AndroidSwipeLayout/blob/master/demo/src/main/java/com/daimajia/swipedemo/adapter/ArraySwipeAdapterSample.java)

---

Well done! You just finished the entire tutorial of `SwipeLayout`! 

Now, enjoy it! 
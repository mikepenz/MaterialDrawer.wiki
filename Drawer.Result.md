### Documentation

#### `public DrawerLayout getDrawerLayout()`

Get the DrawerLayout of the current drawer

 * **Returns:** 

#### `public void openDrawer()`

Open the drawer

#### `public void closeDrawer()`

close the drawer

#### `public boolean isDrawerOpen()`

Get the current state of the drawer. True if the drawer is currently open.

 * **Returns:** 

#### `public LinearLayout getSlider()`

get the slider layout of the current drawer. This is the layout containing the ListView

 * **Returns:** 

#### `public FrameLayout getContent()`

get the container frameLayout of the current drawer

 * **Returns:** 

#### `public ListView getListView()`

get the listView of the current drawer

 * **Returns:** 

#### `public BaseDrawerAdapter getAdapter()`

get the BaseDrawerAdapter of the current drawer

 * **Returns:** 

#### `public ArrayList<IDrawerItem> getDrawerItems()`

get all drawerItems of the current drawer

 * **Returns:** 

#### `public View getHeader()`

get the Header View if set else NULL

 * **Returns:** 

#### `public void setHeader(View view)`

method to replace a previous set header

 * **Parameters:** `view` — 

#### `public View getFooter()`

get the Footer View if set else NULL

 * **Returns:** 

#### `public View getStickyFooter()`

get the StickyFooter View if set else NULL

 * **Returns:** 

#### `public ActionBarDrawerToggle getActionBarDrawerToggle()`

get the ActionBarDrawerToggle

 * **Returns:** 

#### `public int getPositionFromIdentifier(IDrawerItem drawerItem)`

calculates the position of an drawerItem. searching by it's identifier

 * **Parameters:** `drawerItem` — 
 * **Returns:** 

#### `public int getPositionFromIdentifier(int identifier)`

calculates the position of an drawerItem. searching by it's identifier

 * **Parameters:** `identifier` — 
 * **Returns:** 

#### `public int getCurrentSelection()`

get the current selection

 * **Returns:** 

#### `public void setSelectionByIdentifier(int identifier)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view!

 * **Parameters:** `identifier` — 

#### `public void setSelectionByIdentifier(int identifier, boolean fireOnClick)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view if you pass fireOnClick = true;

 * **Parameters:**
   * `identifier` — 
   * `fireOnClick` — 

#### `public void setSelection(IDrawerItem drawerItem)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view!

 * **Parameters:** `drawerItem` — 

#### `public void setSelection(IDrawerItem drawerItem, boolean fireOnClick)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view if you pass fireOnClick = true;

 * **Parameters:**
   * `drawerItem` — 
   * `fireOnClick` — 

#### `public void setSelection(int position)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view!

 * **Parameters:** `position` — the position to select

#### `public void setSelection(int position, boolean fireOnClick)`

set the current selection in the drawer NOTE: This will trigger onDrawerItemSelected without a view if you pass fireOnClick = true;

 * **Parameters:**
   * `position` — 
   * `fireOnClick` — 

#### `public void updateItem(IDrawerItem drawerItem)`

update a specific drawer item :D automatically identified by its id

 * **Parameters:** `drawerItem` — 

#### `public void updateItem(IDrawerItem drawerItem, int position)`

Update a drawerItem at a specific position

 * **Parameters:**
   * `drawerItem` — 
   * `position` — 

#### `public void addItem(IDrawerItem drawerItem)`

Add a drawerItem at the end

 * **Parameters:** `drawerItem` — 

#### `public void addItem(IDrawerItem drawerItem, int position)`

Add a drawerItem at a specific position

 * **Parameters:**
   * `drawerItem` — 
   * `position` — 

#### `public void removeItem(int position)`

Remove a drawerItem at a specific position

 * **Parameters:** `position` — 

#### `public void removeAllItems()`

Removes all items from drawer

#### `public void addItems(IDrawerItem... drawerItems)`

add new Items to the current DrawerItem List

 * **Parameters:** `drawerItems` — 

#### `public void setItems(ArrayList<IDrawerItem> drawerItems)`

Replace the current DrawerItems with a new ArrayList of items

 * **Parameters:** `drawerItems` — 

#### `public void setItems(ArrayList<IDrawerItem> drawerItems, boolean switchedItems)`

replace the current DrawerItems with the new ArrayList.

 * **Parameters:**
   * `drawerItems` — 
   * `switchedItems` — 

#### `public void updateName(int nameRes, int position)`

Update the name of a drawer item if its an instance of nameable

 * **Parameters:**
   * `nameRes` — 
   * `position` — 

#### `public void updateName(String name, int position)`

Update the name of a drawer item if its an instance of nameable

 * **Parameters:**
   * `name` — 
   * `position` — 

#### `public void updateBadge(String badge, int position)`

Update the badge of a drawer item if its an instance of badgeable

 * **Parameters:**
   * `badge` — 
   * `position` — 

#### `public void updateIcon(Drawable icon, int position)`

Update the icon of a drawer item if its an instance of iconable

 * **Parameters:**
   * `icon` — 
   * `position` — 

#### `public void updateIcon(int iconRes, int position)`

Update the icon of a drawer item from an iconRes

 * **Parameters:**
   * `iconRes` — 
   * `position` — 

#### `public void updateIcon(IIcon icon, int position)`

Update the icon of a drawer item if its an instance of iconable

 * **Parameters:**
   * `icon` — 
   * `position` — 

#### `public void setOnDrawerItemClickListener(OnDrawerItemClickListener onDrawerItemClickListener)`

setter for the OnDrawerItemClickListener

 * **Parameters:** `onDrawerItemClickListener` — 

#### `public OnDrawerItemClickListener getOnDrawerItemClickListener()`

method to get the OnDrawerItemClickListener

 * **Returns:** 

#### `public void setOnDrawerItemLongClickListener(OnDrawerItemLongClickListener onDrawerItemLongClickListener)`

setter for the OnDrawerItemLongClickListener

 * **Parameters:** `onDrawerItemLongClickListener` — 

#### `public OnDrawerItemLongClickListener getOnDrawerItemLongClickListener()`

method to get the OnDrawerItemLongClickListener

 * **Returns:** 

#### `public void switchDrawerContent(OnDrawerItemClickListener onDrawerItemClickListener, ArrayList<IDrawerItem> drawerItems, int drawerSelection)`

method to switch the drawer content to new elements

 * **Parameters:**
   * `onDrawerItemClickListener` — 
   * `drawerItems` — 
   * `drawerSelection` — 

#### `public void resetDrawerContent()`

helper method to reset to the original drawerContent

#### `public Bundle saveInstanceState(Bundle savedInstanceState)`

add the values to the bundle for saveInstanceState

 * **Parameters:** `savedInstanceState` — 
 * **Returns:** 
### Documentation

#### `public Drawer withActivity(Activity activity)`

Pass the activity you use the drawer in ;) This is required if you want to set any values by ressource

 * **Parameters:** `activity` — 
 * **Returns:** 

#### `public Drawer withTranslucentActionBarCompatibility(boolean translucentActionBarCompatibility)`

Set this to true to use a translucent StatusBar in an activity with a good old ActionBar. Should be a rare scenario.

 * **Parameters:** `translucentActionBarCompatibility` — 
 * **Returns:** 

#### `public Drawer withDisplayBelowToolbar(boolean displayBelowToolbar)`

Set this to true if you want your drawer to be displayed below the toolbar. Note this will add a margin above the drawer

 * **Parameters:** `displayBelowToolbar` — 
 * **Returns:** 

#### `public Drawer withTranslucentStatusBar(boolean translucentStatusBar)`

Set to false to disable the use of a translucent statusBar

 * **Parameters:** `translucentStatusBar` — 
 * **Returns:** 

#### `public Drawer withToolbar(Toolbar toolbar)`

Add the toolbar which is used in combination with this drawer. NOTE: if you use the drawer in a subActivity you don't need this, if you want to display the back arrow.

 * **Parameters:** `toolbar` — 
 * **Returns:** 

#### `public Drawer withDrawerLayout(DrawerLayout drawerLayout)`

Pass a custom DrawerLayout which will be used. NOTE: This requires the same structure as the drawer.xml

 * **Parameters:** `drawerLayout` — 
 * **Returns:** 

#### `public Drawer withDrawerLayout(int resLayout)`

Pass a custom DrawerLayout Resource which will be used. NOTE: This requires the same structure as the drawer.xml

 * **Parameters:** `resLayout` — 
 * **Returns:** 

#### `public Drawer withSliderBackgroundColor(int sliderBackgroundColor)`

Set the background color for the Slider. This is the view containing the list.

 * **Parameters:** `sliderBackgroundColor` — 
 * **Returns:** 

#### `public Drawer withSliderBackgroundColorRes(int sliderBackgroundColorRes)`

Set the background color for the Slider from a Resource. This is the view containing the list.

 * **Parameters:** `sliderBackgroundColorRes` — 
 * **Returns:** 

#### `public Drawer withDrawerWidthPx(int drawerWidthPx)`

Set the Drawer width with a pixel value

 * **Parameters:** `drawerWidthPx` — 
 * **Returns:** 

#### `public Drawer withDrawerWidthDp(int drawerWidthDp)`

Set the Drawer width with a dp value

 * **Parameters:** `drawerWidthDp` — 
 * **Returns:** 

#### `public Drawer withDrawerWidthRes(int drawerWidthRes)`

Set the Drawer width with a dimension resource

 * **Parameters:** `drawerWidthRes` — 
 * **Returns:** 

#### `public Drawer withDrawerGravity(int gravity)`

Set the gravity for the drawer. START, LEFT | RIGHT, END

 * **Parameters:** `gravity` — 
 * **Returns:** 

#### `public Drawer withAccountHeader(AccountHeader.Result accountHeader)`

Add a AccountSwitcherHeader which will be used in this drawer instance. NOTE: This will overwrite any set headerView.

 * **Parameters:** `accountHeader` — 
 * **Returns:** 

#### `public Drawer withActionBarDrawerToggleAnimated(boolean actionBarDrawerToggleAnimated)`

Set this to true if you want the ActionBarDrawerToggle to be animated. NOTE: This will only work if the built in ActionBarDrawerToggle is used. Enable it by setting withActionBarDrawerToggle to true

 * **Parameters:** `actionBarDrawerToggleAnimated` — 
 * **Returns:** 

#### `public Drawer withActionBarDrawerToggle(boolean actionBarDrawerToggleEnabled)`

Set this to false if you don't need the included ActionBarDrawerToggle

 * **Parameters:** `actionBarDrawerToggleEnabled` — 
 * **Returns:** 

#### `public Drawer withActionBarDrawerToggle(ActionBarDrawerToggle actionBarDrawerToggle)`

Add a custom ActionBarDrawerToggle which will be used in combination with this drawer.

 * **Parameters:** `actionBarDrawerToggle` — 
 * **Returns:** 

#### `public Drawer withHeader(View headerView)`

Add a header to the Drawer ListView. This can be any view

 * **Parameters:** `headerView` — 
 * **Returns:** 

#### `public Drawer withHeader(int headerViewRes)`

Add a header to the Drawer ListView defined by a resource.

 * **Parameters:** `headerViewRes` — 
 * **Returns:** 

#### `public Drawer withHeaderClickable(boolean headerClickable)`

Set this to true if you want the header to be clickable

 * **Parameters:** `headerClickable` — 
 * **Returns:** 

#### `public Drawer withHeaderDivider(boolean headerDivider)`

Set this to false if you don't need the divider below the header

 * **Parameters:** `headerDivider` — 
 * **Returns:** 

#### `public Drawer withFooter(View footerView)`

Add a footer to the Drawer ListView. This can be any view

 * **Parameters:** `footerView` — 
 * **Returns:** 

#### `public Drawer withFooter(int footerViewRes)`

Add a footer to the Drawer ListView defined by a resource.

 * **Parameters:** `footerViewRes` — 
 * **Returns:** 

#### `public Drawer withFooterClickable(boolean footerClickable)`

Set this to true if you want the footer to be clickable

 * **Parameters:** `footerClickable` — 
 * **Returns:** 

#### `public Drawer withFooterDivider(boolean footerDivider)`

Set this to false if you don't need the divider above the footer

 * **Parameters:** `footerDivider` — 
 * **Returns:** 

#### `public Drawer withStickyFooter(View stickyFooter)`

Add a sticky footer below the Drawer ListView. This can be any view

 * **Parameters:** `stickyFooter` — 
 * **Returns:** 

#### `public Drawer withStickyFooter(int stickyFooterRes)`

Add a sticky footer below the Drawer ListView defined by a resource.

 * **Parameters:** `stickyFooterRes` — 
 * **Returns:** 

#### `public Drawer withFireOnInitialOnClick(boolean fireOnInitialOnClick)`

Set this to true if you love to get an initial onClick event after the build method is called

 * **Parameters:** `fireOnInitialOnClick` — 
 * **Returns:** 

#### `public Drawer withSelectedItem(int selectedItem)`

Set this to the index of the item, you would love to select upon start

 * **Parameters:** `selectedItem` — 
 * **Returns:** 

#### `public Drawer withListView(ListView listView)`

Define a custom ListView which will be used in the drawer NOTE: this is not recommended

 * **Parameters:** `listView` — 
 * **Returns:** 

#### `public Drawer withAdapter(BaseDrawerAdapter adapter)`

Define a custom Adapter which will be used in the drawer NOTE: this is not recommended

 * **Parameters:** `adapter` — 
 * **Returns:** 

#### `public Drawer withDrawerItems(ArrayList<IDrawerItem> drawerItems)`

Set the initial List of IDrawerItems for the Drawer

 * **Parameters:** `drawerItems` — 
 * **Returns:** 

#### `public Drawer addDrawerItems(IDrawerItem... drawerItems)`

Add a initial DrawerItem or a DrawerItem Array for the Drawer

 * **Parameters:** `drawerItems` — 
 * **Returns:** 

#### `public Drawer withCloseOnClick(boolean closeOnClick)`

Set this to false if the drawer should stay opened after an item was clicked

 * **Parameters:** `closeOnClick` — 
 * **Returns:** this

#### `public Drawer withDelayOnDrawerClose(int delayOnDrawerClose)`

Define the delay for the drawer close operation after a click. This is a small trick to improve the speed (and remove lag) if you open a new activity after a DrawerItem was selected. NOTE: Disable this by passing -1

 * **Parameters:** `delayOnDrawerClose` — -1 to disable
 * **Returns:** this

#### `public Drawer withOnDrawerListener(OnDrawerListener onDrawerListener)`

Define a OnDrawerListener for this Drawer

 * **Parameters:** `onDrawerListener` — 
 * **Returns:** this

#### `public Drawer withOnDrawerItemClickListener(OnDrawerItemClickListener onDrawerItemClickListener)`

Define a OnDrawerItemClickListener for this Drawer

 * **Parameters:** `onDrawerItemClickListener` — 
 * **Returns:** 

#### `public Drawer withOnDrawerItemLongClickListener(OnDrawerItemLongClickListener onDrawerItemLongClickListener)`

Define a OnDrawerItemLongClickListener for this Drawer

 * **Parameters:** `onDrawerItemLongClickListener` — 
 * **Returns:** 

#### `public Drawer withOnDrawerItemSelectedListener(OnDrawerItemSelectedListener onDrawerItemSelectedListener)`

Define a OnDrawerItemSelectedListener for this Drawer

 * **Parameters:** `onDrawerItemSelectedListener` — 
 * **Returns:** 

#### `public Drawer withSavedInstance(Bundle savedInstance)`

Set the Bundle (savedInstance) which is passed by the activity. No need to null-check everything is handled automatically

 * **Parameters:** `savedInstance` — 
 * **Returns:** 

#### `public Result build()`

Build and add the Drawer to your activity

 * **Returns:** 

#### `public Result append(Result result)`

Call this method to append a new Drawer to a existing Drawer.

 * **Parameters:** `result` — the Drawer.Result of an existing Drawer
 * **Returns:** 

#### `private void createContent()`

the helper method to create the content for the drawer

#### `private IDrawerItem getDrawerItem(int position, boolean includeOffset)`

get the drawerItem at a specific position

 * **Parameters:** `position` — 
 * **Returns:** 

#### `private boolean checkDrawerItem(int position, boolean includeOffset)`

check if the item is within the bounds of the list

 * **Parameters:**
   * `position` — 
   * `includeOffset` — 
 * **Returns:** 

#### `private DrawerLayout.LayoutParams processDrawerLayoutParams(DrawerLayout.LayoutParams params)`

helper to extend the layoutParams of the drawer

 * **Parameters:** `params` — 
 * **Returns:** 
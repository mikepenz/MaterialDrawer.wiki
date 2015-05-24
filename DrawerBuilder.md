### Documentation

#### `public DrawerBuilder withActivity(Activity activity)`

Pass the activity you use the DrawerBuilder in ;) This is required if you want to set any values by ressource

 * **Parameters:** `activity` — 
 * **Returns:** 

#### `public DrawerBuilder withTranslucentActionBarCompatibility(boolean translucentActionBarCompatibility)`

Set this to true to use a translucent StatusBar in an activity with a good old ActionBar. Should be a rare scenario.

 * **Parameters:** `translucentActionBarCompatibility` — 
 * **Returns:** 

#### `public DrawerBuilder withDisplayBelowToolbar(boolean displayBelowToolbar)`

Set this to true if you want your DrawerBuilder to be displayed below the toolbar. Note this will add a margin above the drawer

 * **Parameters:** `displayBelowToolbar` — 
 * **Returns:** 

#### `public DrawerBuilder withTranslucentStatusBar(boolean translucentStatusBar)`

Set to false to disable the use of a translucent statusBar

 * **Parameters:** `translucentStatusBar` — 
 * **Returns:** 

#### `public DrawerBuilder withToolbar(Toolbar toolbar)`

Add the toolbar which is used in combination with this drawer. NOTE: if you use the DrawerBuilder in a subActivity you don't need this, if you want to display the back arrow.

 * **Parameters:** `toolbar` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerLayout(DrawerLayout drawerLayout)`

Pass a custom DrawerLayout which will be used. NOTE: This requires the same structure as the drawer.xml

 * **Parameters:** `drawerLayout` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerLayout(int resLayout)`

Pass a custom DrawerLayout Resource which will be used. NOTE: This requires the same structure as the drawer.xml

 * **Parameters:** `resLayout` — 
 * **Returns:** 

#### `public DrawerBuilder withSliderBackgroundColor(int sliderBackgroundColor)`

Set the background color for the Slider. This is the view containing the list.

 * **Parameters:** `sliderBackgroundColor` — 
 * **Returns:** 

#### `public DrawerBuilder withSliderBackgroundColorRes(int sliderBackgroundColorRes)`

Set the background color for the Slider from a Resource. This is the view containing the list.

 * **Parameters:** `sliderBackgroundColorRes` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerWidthPx(int drawerWidthPx)`

Set the DrawerBuilder width with a pixel value

 * **Parameters:** `drawerWidthPx` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerWidthDp(int drawerWidthDp)`

Set the DrawerBuilder width with a dp value

 * **Parameters:** `drawerWidthDp` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerWidthRes(int drawerWidthRes)`

Set the DrawerBuilder width with a dimension resource

 * **Parameters:** `drawerWidthRes` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerGravity(int gravity)`

Set the gravity for the drawer. START, LEFT | RIGHT, END

 * **Parameters:** `gravity` — 
 * **Returns:** 

#### `public DrawerBuilder withAccountHeader(AccountHeader accountHeader)`

Add a AccountSwitcherHeader which will be used in this DrawerBuilder instance. NOTE: This will overwrite any set headerView.

 * **Parameters:** `accountHeader` — 
 * **Returns:** 

#### `public DrawerBuilder withActionBarDrawerToggleAnimated(boolean actionBarDrawerToggleAnimated)`

Set this to true if you want the ActionBarDrawerToggle to be animated. NOTE: This will only work if the built in ActionBarDrawerToggle is used. Enable it by setting withActionBarDrawerToggle to true

 * **Parameters:** `actionBarDrawerToggleAnimated` — 
 * **Returns:** 

#### `public DrawerBuilder withActionBarDrawerToggle(boolean actionBarDrawerToggleEnabled)`

Set this to false if you don't need the included ActionBarDrawerToggle

 * **Parameters:** `actionBarDrawerToggleEnabled` — 
 * **Returns:** 

#### `public DrawerBuilder withActionBarDrawerToggle(ActionBarDrawerToggle actionBarDrawerToggle)`

Add a custom ActionBarDrawerToggle which will be used in combination with this drawer.

 * **Parameters:** `actionBarDrawerToggle` — 
 * **Returns:** 

#### `public DrawerBuilder withHeader(View headerView)`

Add a header to the DrawerBuilder ListView. This can be any view

 * **Parameters:** `headerView` — 
 * **Returns:** 

#### `public DrawerBuilder withHeader(int headerViewRes)`

Add a header to the DrawerBuilder ListView defined by a resource.

 * **Parameters:** `headerViewRes` — 
 * **Returns:** 

#### `public DrawerBuilder withHeaderClickable(boolean headerClickable)`

Set this to true if you want the header to be clickable

 * **Parameters:** `headerClickable` — 
 * **Returns:** 

#### `public DrawerBuilder withHeaderDivider(boolean headerDivider)`

Set this to false if you don't need the divider below the header

 * **Parameters:** `headerDivider` — 
 * **Returns:** 

#### `public DrawerBuilder withFooter(View footerView)`

Add a footer to the DrawerBuilder ListView. This can be any view

 * **Parameters:** `footerView` — 
 * **Returns:** 

#### `public DrawerBuilder withFooter(int footerViewRes)`

Add a footer to the DrawerBuilder ListView defined by a resource.

 * **Parameters:** `footerViewRes` — 
 * **Returns:** 

#### `public DrawerBuilder withFooterClickable(boolean footerClickable)`

Set this to true if you want the footer to be clickable

 * **Parameters:** `footerClickable` — 
 * **Returns:** 

#### `public DrawerBuilder withFooterDivider(boolean footerDivider)`

Set this to false if you don't need the divider above the footer

 * **Parameters:** `footerDivider` — 
 * **Returns:** 

#### `public DrawerBuilder withStickyFooter(View stickyFooter)`

Add a sticky footer below the DrawerBuilder ListView. This can be any view

 * **Parameters:** `stickyFooter` — 
 * **Returns:** 

#### `public DrawerBuilder withStickyFooter(int stickyFooterRes)`

Add a sticky footer below the DrawerBuilder ListView defined by a resource.

 * **Parameters:** `stickyFooterRes` — 
 * **Returns:** 

#### `public DrawerBuilder withFireOnInitialOnClick(boolean fireOnInitialOnClick)`

Set this to true if you love to get an initial onClick event after the build method is called

 * **Parameters:** `fireOnInitialOnClick` — 
 * **Returns:** 

#### `public DrawerBuilder withSelectedItem(int selectedItem)`

Set this to the index of the item, you would love to select upon start

 * **Parameters:** `selectedItem` — 
 * **Returns:** 

#### `public DrawerBuilder withListView(ListView listView)`

Define a custom ListView which will be used in the DrawerBuilder NOTE: this is not recommended

 * **Parameters:** `listView` — 
 * **Returns:** 

#### `public DrawerBuilder withAdapter(BaseDrawerAdapter adapter)`

Define a custom Adapter which will be used in the DrawerBuilder NOTE: this is not recommended

 * **Parameters:** `adapter` — 
 * **Returns:** 

#### `public DrawerBuilder withDrawerItems(ArrayList<IDrawerItem> drawerItems)`

Set the initial List of IDrawerItems for the Drawer

 * **Parameters:** `drawerItems` — 
 * **Returns:** 

#### `public DrawerBuilder addDrawerItems(IDrawerItem... drawerItems)`

Add a initial DrawerItem or a DrawerItem Array for the Drawer

 * **Parameters:** `drawerItems` — 
 * **Returns:** 

#### `public DrawerBuilder withCloseOnClick(boolean closeOnClick)`

Set this to false if the DrawerBuilder should stay opened after an item was clicked

 * **Parameters:** `closeOnClick` — 
 * **Returns:** this

#### `public DrawerBuilder withDelayOnDrawerClose(int delayOnDrawerClose)`

Define the delay for the DrawerBuilder close operation after a click. This is a small trick to improve the speed (and remove lag) if you open a new activity after a DrawerItem was selected. NOTE: Disable this by passing -1

 * **Parameters:** `delayOnDrawerClose` — -1 to disable
 * **Returns:** this

#### `public DrawerBuilder withOnDrawerListener(OnDrawerListener onDrawerListener)`

Define a OnDrawerListener for this Drawer

 * **Parameters:** `onDrawerListener` — 
 * **Returns:** this

#### `public DrawerBuilder withOnDrawerItemClickListener(OnDrawerItemClickListener onDrawerItemClickListener)`

Define a OnDrawerItemClickListener for this Drawer

 * **Parameters:** `onDrawerItemClickListener` — 
 * **Returns:** 

#### `public DrawerBuilder withOnDrawerItemLongClickListener(OnDrawerItemLongClickListener onDrawerItemLongClickListener)`

Define a OnDrawerItemLongClickListener for this Drawer

 * **Parameters:** `onDrawerItemLongClickListener` — 
 * **Returns:** 

#### `public DrawerBuilder withOnDrawerItemSelectedListener(OnDrawerItemSelectedListener onDrawerItemSelectedListener)`

Define a OnDrawerItemSelectedListener for this Drawer

 * **Parameters:** `onDrawerItemSelectedListener` — 
 * **Returns:** 

#### `public DrawerBuilder withSavedInstance(Bundle savedInstance)`

Set the Bundle (savedInstance) which is passed by the activity. No need to null-check everything is handled automatically

 * **Parameters:** `savedInstance` — 
 * **Returns:** 

#### `public Drawer build()`

Build and add the DrawerBuilder to your activity

 * **Returns:** 

#### `public Drawer append(Drawer result)`

Call this method to append a new DrawerBuilder to a existing Drawer.

 * **Parameters:** `result` — the Drawer of an existing Drawer
 * **Returns:** 
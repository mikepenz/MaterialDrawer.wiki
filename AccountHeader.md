### Documentation

#### `public AccountHeader withActivity(Activity activity)`

Pass the activity you use the drawer in ;)

 * **Parameters:** `activity` — 
 * **Returns:** 

#### `public AccountHeader withCompactStyle(boolean compactStyle)`

Defines if we should use the compact style for the header.

 * **Parameters:** `compactStyle` — 
 * **Returns:** 

#### `public AccountHeader withHeightPx(int heightPx)`

set the height for the header

 * **Parameters:** `heightPx` — 
 * **Returns:** 

#### `public AccountHeader withHeightDp(int heightDp)`

set the height for the header

 * **Parameters:** `heightDp` — 
 * **Returns:** 

#### `public AccountHeader withHeightRes(int heightRes)`

set the height for the header by resource

 * **Parameters:** `heightRes` — 
 * **Returns:** 

#### `public AccountHeader withTextColor(int textColor)`

set the background for the slider as color

 * **Parameters:** `textColor` — 
 * **Returns:** 

#### `public AccountHeader withTextColorRes(int textColorRes)`

set the background for the slider as resource

 * **Parameters:** `textColorRes` — 
 * **Returns:** 

#### `public AccountHeader withSelectionFirstLine(String selectionFirstLine)`

set this to define the first line in the selection area if there is no profile note this will block any values from profiles!

 * **Parameters:** `selectionFirstLine` — 
 * **Returns:** 

#### `public AccountHeader withSelectionSecondLine(String selectionSecondLine)`

set this to define the second line in the selection area if there is no profile note this will block any values from profiles!

 * **Parameters:** `selectionSecondLine` — 
 * **Returns:** 

#### `public AccountHeader withTranslucentStatusBar(boolean translucentStatusBar)`

Set or disable this if you use a translucent statusbar

 * **Parameters:** `translucentStatusBar` — 
 * **Returns:** 

#### `public AccountHeader withHeaderBackground(Drawable headerBackground)`

set the background for the slider as color

 * **Parameters:** `headerBackground` — 
 * **Returns:** 

#### `public AccountHeader withHeaderBackground(int headerBackgroundRes)`

set the background for the header as resource

 * **Parameters:** `headerBackgroundRes` — 
 * **Returns:** 

#### `public AccountHeader withHeaderBackgroundScaleType(ImageView.ScaleType headerBackgroundScaleType)`

define the ScaleType for the header background

 * **Parameters:** `headerBackgroundScaleType` — 
 * **Returns:** 

#### `public AccountHeader withProfileImagesVisible(boolean profileImagesVisible)`

define if the profile images in the header are shown or not

 * **Parameters:** `profileImagesVisible` — 
 * **Returns:** 

#### `public AccountHeader withProfileImagesClickable(boolean profileImagesClickable)`

enable or disable the profile images to be clickable

 * **Parameters:** `profileImagesClickable` — 
 * **Returns:** 

#### `public AccountHeader withThreeSmallProfileImages(boolean threeSmallProfileImages)`

enable the extended profile icon view with 3 small header images instead of two

 * **Parameters:** `threeSmallProfileImages` — 
 * **Returns:** 

#### `public AccountHeader withOnAccountHeaderSelectionViewClickListener(OnAccountHeaderSelectionViewClickListener onAccountHeaderSelectionViewClickListener)`

set a onSelection listener for the selection box

 * **Parameters:** `onAccountHeaderSelectionViewClickListener` — 
 * **Returns:** 

#### `public AccountHeader withSelectionListEnabledForSingleProfile(boolean selectionListEnabledForSingleProfile)`

enable or disable the selection list if there is only a single profile

 * **Parameters:** `selectionListEnabledForSingleProfile` — 
 * **Returns:** 

#### `public AccountHeader withSelectionListEnabled(boolean selectionListEnabled)`

enable or disable the selection list

 * **Parameters:** `selectionListEnabled` — 
 * **Returns:** 

#### `public AccountHeader withAccountHeader(View accountHeader)`

You can pass a custom view for the drawer lib. note this requires the same structure as the drawer.xml

 * **Parameters:** `accountHeader` — 
 * **Returns:** 

#### `public AccountHeader withAccountHeader(int resLayout)`

You can pass a custom layout for the drawer lib. see the drawer.xml in layouts of this lib on GitHub

 * **Parameters:** `resLayout` — 
 * **Returns:** 

#### `public AccountHeader withProfiles(ArrayList<IProfile> profiles)`

set the arrayList of DrawerItems for the drawer

 * **Parameters:** `profiles` — 
 * **Returns:** 

#### `public AccountHeader addProfiles(IProfile... profiles)`

add single ore more DrawerItems to the Drawer

 * **Parameters:** `profiles` — 
 * **Returns:** 

#### `public AccountHeader withOnAccountHeaderListener(OnAccountHeaderListener onAccountHeaderListener)`

add a listener for the accountHeader

 * **Parameters:** `onAccountHeaderListener` — 
 * **Returns:** 

#### `public AccountHeader withDrawer(Drawer.Result drawer)`

 * **Parameters:** `drawer` — 
 * **Returns:** 

#### `public AccountHeader withSavedInstance(Bundle savedInstance)`

create the drawer with the values of a savedInstance

 * **Parameters:** `savedInstance` — 
 * **Returns:** 

#### `public Result build()`

 * **Returns:** 
### Documentation

#### `public AccountHeaderBuilder withActivity(Activity activity)`

Pass the activity you use the drawer in ;)

 * **Parameters:** `activity` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withCompactStyle(boolean compactStyle)`

Defines if we should use the compact style for the header.

 * **Parameters:** `compactStyle` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeightPx(int heightPx)`

set the height for the header

 * **Parameters:** `heightPx` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeightDp(int heightDp)`

set the height for the header

 * **Parameters:** `heightDp` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeightRes(int heightRes)`

set the height for the header by resource

 * **Parameters:** `heightRes` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withTextColor(int textColor)`

set the background for the slider as color

 * **Parameters:** `textColor` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withTextColorRes(int textColorRes)`

set the background for the slider as resource

 * **Parameters:** `textColorRes` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withSelectionFirstLine(String selectionFirstLine)`

set this to define the first line in the selection area if there is no profile note this will block any values from profiles!

 * **Parameters:** `selectionFirstLine` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withSelectionSecondLine(String selectionSecondLine)`

set this to define the second line in the selection area if there is no profile note this will block any values from profiles!

 * **Parameters:** `selectionSecondLine` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withTranslucentStatusBar(boolean translucentStatusBar)`

Set or disable this if you use a translucent statusbar

 * **Parameters:** `translucentStatusBar` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeaderBackground(Drawable headerBackground)`

set the background for the slider as color

 * **Parameters:** `headerBackground` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeaderBackground(int headerBackgroundRes)`

set the background for the header as resource

 * **Parameters:** `headerBackgroundRes` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withHeaderBackgroundScaleType(ImageView.ScaleType headerBackgroundScaleType)`

define the ScaleType for the header background

 * **Parameters:** `headerBackgroundScaleType` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withProfileImagesVisible(boolean profileImagesVisible)`

define if the profile images in the header are shown or not

 * **Parameters:** `profileImagesVisible` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withProfileImagesClickable(boolean profileImagesClickable)`

enable or disable the profile images to be clickable

 * **Parameters:** `profileImagesClickable` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withThreeSmallProfileImages(boolean threeSmallProfileImages)`

enable the extended profile icon view with 3 small header images instead of two

 * **Parameters:** `threeSmallProfileImages` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withOnAccountHeaderSelectionViewClickListener(OnAccountHeaderSelectionViewClickListener onAccountHeaderSelectionViewClickListener)`

set a onSelection listener for the selection box

 * **Parameters:** `onAccountHeaderSelectionViewClickListener` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withSelectionListEnabledForSingleProfile(boolean selectionListEnabledForSingleProfile)`

enable or disable the selection list if there is only a single profile

 * **Parameters:** `selectionListEnabledForSingleProfile` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withSelectionListEnabled(boolean selectionListEnabled)`

enable or disable the selection list

 * **Parameters:** `selectionListEnabled` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withAccountHeader(View accountHeader)`

You can pass a custom view for the drawer lib. note this requires the same structure as the drawer.xml

 * **Parameters:** `accountHeader` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withAccountHeader(int resLayout)`

You can pass a custom layout for the drawer lib. see the drawer.xml in layouts of this lib on GitHub

 * **Parameters:** `resLayout` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withProfiles(ArrayList<IProfile> profiles)`

set the arrayList of DrawerItems for the drawer

 * **Parameters:** `profiles` — 
 * **Returns:** 

#### `public AccountHeaderBuilder addProfiles(IProfile... profiles)`

add single ore more DrawerItems to the Drawer

 * **Parameters:** `profiles` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withOnAccountHeaderListener(OnAccountHeaderListener onAccountHeaderListener)`

add a listener for the accountHeader

 * **Parameters:** `onAccountHeaderListener` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withDrawer(Drawer drawer)`

 * **Parameters:** `drawer` — 
 * **Returns:** 

#### `public AccountHeaderBuilder withSavedInstance(Bundle savedInstance)`

create the drawer with the values of a savedInstance

 * **Parameters:** `savedInstance` — 
 * **Returns:** 

#### `public AccountHeader build()`

 * **Returns:** 
### Documentation

#### `public View getView()`

Get the Root view for the Header

 * **Returns:** 

#### `public void setDrawer(Drawer.Result drawer)`

Set the drawer for the AccountHeader so we can use it for the select

 * **Parameters:** `drawer` — 

#### `public ImageView getHeaderBackgroundView()`

Returns the header background view so the dev can set everything on it

 * **Returns:** 

#### `public void setBackground(Drawable headerBackground)`

Set the background for the Header

 * **Parameters:** `headerBackground` — 

#### `public void setBackgroundRes(int headerBackgroundRes)`

Set the background for the Header as resource

 * **Parameters:** `headerBackgroundRes` — 

#### `public void toggleSelectionList(Context ctx)`

Toggle the selection list (show or hide it)

 * **Parameters:** `ctx` — 

#### `public boolean isSelectionListShown()`

returns if the selection list is currently shown

 * **Returns:** 

#### `public ArrayList<IProfile> getProfiles()`

returns the current list of profiles set for this header

 * **Returns:** 

#### `public void setProfiles(ArrayList<IProfile> profiles)`

Set a new list of profiles for the header

 * **Parameters:** `profiles` — 

#### `public void addProfiles(IProfile... profiles)`

Add new profiles to the existing list of profiles

 * **Parameters:** `profiles` — 

#### `public void addProfile(IProfile profile, int position)`

Add a new profile at a specific position to the list

 * **Parameters:**
   * `profile` — 
   * `position` — 

#### `public void removeProfile(int position)`

remove a profile from the given position

 * **Parameters:** `position` — 

#### `public void removeProfile(IProfile profile)`

try to remove the given profile

 * **Parameters:** `profile` — 

#### `public Bundle saveInstanceState(Bundle savedInstanceState)`

add the values to the bundle for saveInstanceState

 * **Parameters:** `savedInstanceState` — 
 * **Returns:** 
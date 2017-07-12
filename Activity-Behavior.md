# Structure

### AppCompta  -->  Activity_A  -->  MainActivity

### MainActivity  -->  Entries
                  -->  Pictures
                  -->  Tags

### Entries       -->  Domus
                  -->  Faves
                  -->  ChosenTag

# Base Class
As of right now there is a base class called Activity_A. This activity extends the class AppCompat in the Android SDK and allows the user to tailer a UI that spans many phones and many build numbers. It also handles events that all classes should incorporate such as password checking under certain circumstances. Will be changed in future update.

# MainActivity Class
This class extends the base class (Activity_A) and has behavior specifically tailored to an activity that has a RecyclerView and SideNavigation. Here the Adapter for the RecyclerView is created. When the class is inherited it is a good idea to use the two generics specified in MainActivity. The generics facilitate abstracting the Adapter and the LayoutManager. Finally, here is where all variables that are necessary for its children to get initialized and read from the bundle depending on the apps state.

# Entries
Entries extends MainActivity. The main job of this activity is to abstract certain things a number of sub activities need. These include; a SnackBar, handling favorites, and handling deletions. The children that extend this are only those that have a need for such actions.
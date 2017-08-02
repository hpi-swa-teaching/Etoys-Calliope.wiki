- Start by setting up a fresh Squeak image
- Save it and close all windows
- Then simply execute this code in a workspace  

~~~
    ReleaseBuilderSqueakland
     intermediatePrepareForUsers.  
    Preferences
     disable: #noviceMode;  
     enable: #generalizedYellowButtonMenu;  
     enable: #showAdvancedNavigatorButtons;  
     disable: #eToyFriendly.  
    TheWorldMainDockingBar showWorldMainDockingBar: true.
~~~
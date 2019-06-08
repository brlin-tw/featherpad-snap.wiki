## Maintenance
* [x] [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-featherpad/11714)
* [x] [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu/comments/byboz8/call_for_testing_featherpad/)

## Call for testing: FeatherPad
I would like to announce a call of testing for the unofficial FeatherPad snap.  FeatherPad is a lightweight Qt5 plain-text editor for Linux.

![Screenshot](https://cdn.statically.io/gh/Lin-Buo-Ren/featherpad-snap/ecbf2474/snap/local/screenshots/main-interface.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/featherpad)

or, in a terminal: 

    # Install the snap #
    sudo snap install --channel=beta featherpad
    
    # Connect the snap to optional security confinement interfaces #
    ## For loading/saving files under `/mnt` and `/media` ##
    sudo snap connect featherpad:removable-media
    
    # Launch the application #
    featherpad
    snap run featherpad # If you have another existing installation

## What to test
* Can you properly launch the application?
* Do you notice any problems during using the application?

## How to contribute
Here's the source repository of the snap: <https://github.com/Lin-Buo-Ren/featherpad-snap>

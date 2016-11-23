Welcome to the artistic-styles wiki!

# Artistic Styles

## About
Add more about the project here

## [Links](links)
This page contains documents and links to the work we will refer to

## Technology
 * Theano
 * Caffe
 * keras

## Tools
 * tmux [tutorial](https://danielmiessler.com/study/tmux/#gs.hVgiHSs)
    - intro : look up the following terms
        - session, [windows and panes](https://danielmiessler.com/study/tmux/#windowspanes)
        - [tmux shortcut](https://danielmiessler.com/study/tmux/#shortcut)
    - basic
    ```
    tmux new-session -s session1            # create a new session
    ctrl+b, d                               # detach
    tmux attach -t session1                 # attach to a new session
    ctrl+b, c                               # create a new window
    ctrl+b, [0-9]                           # go to a window
    ```
    - intermediate
        - go through the [reference](https://danielmiessler.com/study/tmux/#reference)
        - instead of ```tmux```, use ```tmux -S /path/to/tmux-shared``` to share tmux screens (so long as the file /path/to/tmux-shared is accessible to users)

## Questions
 * Which layers could we extract the information?
    - conv1_1, conv2_1, conv3_1, conv4_1, conv5_1
 * Reconstruction of images
    - Model
    - Weights
    - How to train

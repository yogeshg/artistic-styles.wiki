Welcome to the artistic-styles wiki!

# Artistic Styles

## About
Add more about the project here

## Links
 * [A Neural Algorithm of Artistic Style](https://arxiv.org/pdf/1508.06576v2.pdf)
 * [VGG - Visual Geometry Group](http://www.robots.ox.ac.uk/~vgg/)
    - Very Deep Convolutional Networks for Large-Scale Image Recognition [Paper](https://arxiv.org/pdf/1409.1556.pdf)
    - [Results] http://www.robots.ox.ac.uk/~vgg/research/very_deep/
    - [Thank You Toronto](https://www.cs.toronto.edu/~frossard/post/vgg16/)
 * Paper 2
 * [Tutorial](http://www.robots.ox.ac.uk/~vgg/practicals/cnn/) // Tutorial on how VGG was coded
 * [CNN](http://deeplearning.net/tutorial/lenet.html) Convolutional Neural Networks as described on deeplearning.net website; includes code samples for Theano
 * [jcjohnson-neural-style] (https://github.com/jcjohnson/neural-style)
 * [Lecture on Con-nets](https://youtu.be/u6aEYuemt0M?t=52m5s)// lecture explaining con Nets and their history most useful for us is the section starting at 52m which talks about using a pre-trained con-net eg VGG and appending a new task to the end. Exactly what was done for the paper we are investigating.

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

# Project Description

INTENT-R is an AI that will predict player's actions in a game. The game we have chosen to test it on is a  free, open-source real time strategy game call 0 A.D. We are going to use two different machine learning approaches. The first involves k-means data clustering followed by SVM classification. The second involves reinforcement learning followed by reverse reinforcement learning.

# Team Members

* David Menager
* Daniel Collins
* Kaleb Goering 
* Preston Robertson
* Christian Warner
* Katherine Wu

# Midterm Goals

* We plan to be done with our Machine Learning Approach to the problem. Our code on the game side (the client) will send state data to the server which is hosted on an Amazon Web Service. The server will cluster the state data and apply labels to each cluster. We will shift these labels some n time steps backwards. We use the states and those associated labels to train the classifier. When the classifier will then attempt to predict future states by classifying new data.

# Meeting Times

Wednesdays 1300-1500 (in lab)

# Link

Source Repo: https://github.com/dmenager/0ad
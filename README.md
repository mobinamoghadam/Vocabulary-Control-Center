Vocabulary Control Center (Java)

This project implements a console-based vocabulary management system. Users can create, browse, edit, and search vocabulary topics, where each topic contains its own list of words. Topics and their word lists are stored using a custom singly linked list implementation. The program provides an interactive text-based menu that allows users to manipulate topics, modify the words they contain, and load vocabulary data from files.

Features

Create and manage multiple vocabulary topics

Insert new topics before or after existing ones

Remove or modify topics

Add, remove, or change words within any topic

Browse all words in a selected topic

Search for a word across all topics

Display all words beginning with a specific letter

Load topics and words from an external text file

Project Structure

src/
└── A3_comp249/
  ├── Driver.java     # Main controller and menu logic
  ├── SinglyLinkedList.java # Custom linked list storing words
  └── Vocab.java     # Topic manager and operations

A3_input_file.txt    # Example vocabulary input file
module-info.java    # Java module configuration

How to Run

Compile the project:
javac src/A3_comp249/*.java

Run the application:
java A3_comp249.Driver

Input File Format

The file used for loading topics must follow this pattern:

#TopicName
word1
word2
word3

#AnotherTopic
word1
word2

Each topic begins with “#”, followed by its list of words. Blank lines separate topics.

Class Overview

Driver.java
Handles user interaction, menu navigation, and calling operations from Vocab and SinglyLinkedList.

Vocab.java
Manages all topics, supports adding, removing, inserting, editing, and searching topics and words.

SinglyLinkedList.java
Custom linked list storing the words belonging to each topic.

Purpose

This project demonstrates Java concepts including linked lists, file processing, menu-driven interfaces, and structured data organization.

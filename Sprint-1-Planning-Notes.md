# sprint review
- George
  - WearOS support is limited from Flutter
  - no native WatchOS support from Flutter
  - "hello world" for wearOS is done with light firebase integration
  - fitbit support is doable
- Rusty
  - web platform doable on Django framework
  - research on integration w/ firebase + flutter
  - pyrebase is a Python wrapper and Django is built on Python
- Matt
  - Firebase samples: auth, firestore
  - got Flutter and Android Studio installed
- Manca
  - iOS emulator is difficult due to Mac requirement
  - built a Java-based Android app using Android Studio
  - Java may be tough to port to iOS

# sprint planning
- team decided that our minimum viable product (MVP) is 2 platforms: iOS, Android
- tech stack will be: Flutter + firebase
- our branching strategy:
  - master and develop branches are persistent
  - devs make a feature branch and make a Pull Request (PR) when their user story is done to merge their feature branch into develop
  - when the team thinks we have a good increment to release, we'll do a PR from develop into master
- work assigned for this sprint:
  - Matt: run through Flutter tutorial, figure out the GitHub workflow (completed PR tied to a issue resolves the issue?)
  - Manca: run through Flutter tutorial
  - Rusty: run through Flutter tutorial
  - George: set up common firebase, research CI/CD

# sprint retrospective
- Rusty: web or app? app first. web is nice to have.
- George: CI/CD desired
- Matt: weekly meetings keeps a good cadence
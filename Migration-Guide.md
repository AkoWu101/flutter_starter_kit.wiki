If you wanna to use this project as your project' base, i teach you how to migrate it.

**Example:**

Your Package Name / Bundle Id: com.company.flutterTemplate

Your App Name: Flutter Template

Your Root Name: flutter_template

# A) Flutter Part
## A1) Rename Root Folder name

Rename it to **_flutter_template_**

![Project Name](https://i.ibb.co/X3tBLnn/Screen-Shot-2019-01-22-at-11-03-51-AM.png)

## A2) Rename in Dart Source code
Open Android Studio, Replace all _**flutter_starter_kit**_ by _**flutter_template**_

![replace](https://i.ibb.co/GPQhV3H/Screen-Shot-2019-01-22-at-9-46-21-AM.png)

## A3) Force to update Flutter setting
Open pubspec.yaml, click 'Package Update' to force update
![force update](https://i.ibb.co/yQBCnMh/Screen-Shot-2019-01-22-at-9-48-00-AM.png)

# B) Android Part
## B1) Rename package name
Open Android Module in another window
![android module](https://i.ibb.co/r6dLyC8/Screen-Shot-2019-01-22-at-11-15-39-AM.png)

Open AndroidManifest.xml, 

highlight **test** to refactor to company

highlight **flutterstarterkit** to refactor to flutterTemplate
![refactor](https://i.ibb.co/nrff071/Screen-Shot-2019-01-22-at-9-54-11-AM.png)

## B2) Rename bundle id
Open build.gradle under app folder, rename applicationId
![rename applicationId](https://i.ibb.co/M268FC8/Screen-Shot-2019-01-22-at-11-26-00-AM.png)

## B3) Rename App Name
Rename app name in different strings.xml
![rename app anme](https://i.ibb.co/VxPvssJ/Screen-Shot-2019-01-22-at-10-39-01-AM.png)

# C) iOS Part
## C1) Rename bundle id
![rename bundle id](https://i.ibb.co/HFn6LVY/Screen-Shot-2019-01-22-at-11-30-39-AM.png)

## C2) Modify product bundle id
Add $(BUNDLE_SUFFIX) after com.company.flutterTemplate
![rename product bundle id](https://i.ibb.co/7Vrk1yN/Screen-Shot-2019-01-22-at-10-50-23-AM.png)

## C3) Rename App Name
Change APP_NAME in different .xcconfig
![rename app name](https://i.ibb.co/7tNnRnb/Screen-Shot-2019-01-22-at-10-42-21-AM.png)


Finish and Enjoy it!
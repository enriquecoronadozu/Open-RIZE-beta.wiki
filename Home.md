# Information for developers

## How to install basic libraries of RIZE

1.- Clone repository:

`https://github.com/enriquecoronadozu/Open-RIZE-beta.git`

2.- Install the latest version of [node.js](https://nodejs.org/en/)

3.- Install the next Python libraries using pip:

`pip install -U nep`

`pip install -U rize`

4.- Install RIZE package using (inside RIZE folder):

`npm install`

5.- Basic example and NAO/Pepper set of animations in:

https://github.com/enriquecoronadozu/RIZE/releases/download/v1.0/OpenRizeExamples.zip

6.- Unzip, copy and paste **animations** and **projects** folders inside the RIZE main folder (in Ubuntu is located in Documents).

7.- Run RIZE (Linux/developer mode):

`npm start`

## How to distribute Open RIZE in Windows and OSX

Use the next command to build the Open Rize installer

`npm run dist`
 
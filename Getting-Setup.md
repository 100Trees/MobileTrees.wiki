First, follow the setup [here](https://facebook.github.io/react-native/).

Clone this repository, and then run `npm install`.

#### Xcode Specific
1. Open up the project inside of the `/ios` folder.
2. Look for libraries on the right.
3. Follow [this](https://github.com/airbnb/react-native-maps/issues/1193) to fix a library linking issue. Currently (4/27/17) the only modules that need to be linked manually are `react-native-maps` and `react-native-photo-browser`.

#### Android
1. Install genymotion
2. Make sure your path variables are good.

This is the current stackoverflow [page](http://stackoverflow.com/questions/38095524/cannot-evaluate-module-react-native-maps-configuration-with-name-default-n) that is closest to fixing current problem.
## Installing the coding style settings in Intellij

Download the `intellij-java-google-style.xml` file from the [http://code.google.com/p/google-styleguide/](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) repo.

Copy it into your `config/codestyles` folder in your IntelliJ settings folder. Under `Settings > Editor > Code Style` select the google-styleguide as current code style for the Coldab project.

*Source: https://github.com/HPI-Information-Systems/Metanome/wiki/Installing-the-google-styleguide-settings-in-intellij-and-eclipse*

## Install Checkstyle
1. `Settings > Plugins > Install Jetbrains plugins`
2. Search for 'Checkstyle IDEA'
3. Install and restart InteliJ
4. `Settings > Checkstyle > Add configuration`
5. Browse to Coldab directory, and select `checkstyle.xml`

https://plugins.jetbrains.com/plugin/1065-checkstyle-idea
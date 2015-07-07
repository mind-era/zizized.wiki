#Development documentation

## Style guide

Please follow the Twitter [Effective Scala](http://twitter.github.io/effectivescala/) guide.

## Using eclipse

Please add the following (near the end, after `-vmargs`) to the `eclipse.ini` file in case you are using eclipse:

   -Duser.name=FirstNameWithoutAccents LastNameWithoutAccents

Import the [`scala_code_templates.xml`](https://raw.githubusercontent.com/mind-era/zizized/development_docs/scala_code_templates.xml) using the `Window` | `Preferences` | `Scala` | `Editor` | `Templates` | `Import...`.

Use sbt's `eclipse with-source=true` to generate the project and import it to eclipse.
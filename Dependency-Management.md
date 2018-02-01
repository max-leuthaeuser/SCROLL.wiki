## Current Dependencies and Versions ##

From: [build.sbt](https://github.com/max-leuthaeuser/SCROLL/blob/master/build.sbt)

```scala
val akkaVersion = "2.5.7"
val shapelessVersion = "2.3.2"
val scalatestVersion = "3.0.4"
val chocoVersion = "4.0.6"
val slf4jVersion = "1.7.25"
val guavaVersion = "23.5-jre"
val emfcommonVersion = "2.12.0"
val emfecoreVersion = "2.12.0"
val umlVersion = "3.1.0.v201006071150"
```

```scala
"com.google.guava"  % "guava"                  % guavaVersion
"com.typesafe.akka" %% "akka-actor"            % akkaVersion
"com.chuusai"       %% "shapeless"             % shapelessVersion
"org.choco-solver"  % "choco-solver"           % chocoVersion
"org.slf4j"         % "slf4j-simple"           % slf4jVersion
"org.scala-lang"    % "scala-reflect"          % scalaVersion.value
"org.eclipse.emf"   % "org.eclipse.emf.common" % emfcommonVersion
"org.eclipse.emf"   % "org.eclipse.emf.ecore"  % emfecoreVersion
"org.eclipse.uml2"  % "org.eclipse.uml2.uml"   % umlVersion
"org.scalatest"     %% "scalatest"             % scalatestVersion    % "test"
```

## Updating Dependencies ##

[sbt-updates](https://github.com/rtimush/sbt-updates) might help.
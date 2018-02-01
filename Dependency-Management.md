## Current Dependencies and Versions ##

### From: [build.sbt](https://github.com/max-leuthaeuser/SCROLL/blob/master/build.sbt) ###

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
"com.google.guava"    % "guava"                  % guavaVersion
"com.typesafe.akka"   %% "akka-actor"            % akkaVersion
"com.chuusai"         %% "shapeless"             % shapelessVersion
"org.choco-solver"    % "choco-solver"           % chocoVersion
"org.slf4j"           % "slf4j-simple"           % slf4jVersion
"org.scala-lang"      % "scala-reflect"          % scalaVersion.value
"org.eclipse.emf"     % "org.eclipse.emf.common" % emfcommonVersion
"org.eclipse.emf"     % "org.eclipse.emf.ecore"  % emfecoreVersion
"org.eclipse.uml2"    % "org.eclipse.uml2.uml"   % umlVersion
"org.scalatest"       %% "scalatest"             % scalatestVersion    % "test"
```

### From [project/plugins.sbt](https://github.com/max-leuthaeuser/SCROLL/blob/master/project/plugins.sbt): ###

```
"pl.project13.scala"  % "sbt-jmh"                % "0.2.27"
```

### Dependency Descriptions ###
  
 - ```"com.google.guava"    % "guava"                  % guavaVersion```

   *SCROLL* uses Guava Graphs to store the role-playing relationships (see e.g., [ScalaRoleGraph.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/graph/ScalaRoleGraph.scala)).

 - ```"com.typesafe.akka"   %% "akka-actor"            % akkaVersion```

   Akka Finite State Machines are used to implement Role-playing Automatons (see [RolePlayingAutomaton.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/rpa/RolePlayingAutomaton.scala)).

 - ```"com.chuusai"         %% "shapeless"             % shapelessVersion```

   Shapeless is used for Union Types (see [UnionTypes.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/support/UnionTypes.scala)).

 - ```"org.choco-solver"    % "choco-solver"           % chocoVersion```

   This SAT Solver is used to check Role-Group constraints (see [RoleGroups.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/support/RoleGroups.scala)).

 - ```"org.slf4j"           % "slf4j-simple"           % slf4jVersion```

   Used for simple logging (see [Log.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/util/Log.scala)).

 - ```"org.scala-lang"      % "scala-reflect"          % scalaVersion.value```

   Used for all the reflection magic to find role methods / fields (see e.g., [ReflectiveHelper.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/util/ReflectiveHelper.scala)).

 - ```"org.eclipse.emf"     % "org.eclipse.emf.common" % emfcommonVersion```
 - ```"org.eclipse.emf"     % "org.eclipse.emf.ecore"  % emfecoreVersion```
 - ```"org.eclipse.uml2"    % "org.eclipse.uml2.uml"   % umlVersion```

   The above three dependencies are used to import and check [FRaMED](https://github.com/leondart/FRaMED) Ecore models for wellformedness (see the [formal package](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/formal)).

 - ```"org.scalatest"       %% "scalatest"             % scalatestVersion    % "test"```

   Used for all *SCROLL* unit tests (see the [tests package](https://github.com/max-leuthaeuser/SCROLL/tree/master/tests/src/test/scala/scroll/tests)).

 - ```"pl.project13.scala"  % "sbt-jmh"                % "0.2.27"```

   Used for *SCROLL* benchmarks (see the [benchmarks package](https://github.com/max-leuthaeuser/SCROLL/tree/master/benchmark/src/main/scala/scroll/benchmarks)).

## Updating Dependencies ##

[sbt-updates](https://github.com/rtimush/sbt-updates) might help.
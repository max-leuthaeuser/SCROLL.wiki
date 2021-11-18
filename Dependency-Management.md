## Current Dependencies and Versions ##

### Library Dependencies: [Dependencies.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/project/Dependencies.scala) ###

### Project Dependencies [project/plugins.sbt](https://github.com/max-leuthaeuser/SCROLL/blob/master/project/plugins.sbt): ###

### Dependency Descriptions ###
  
 - ```"com.google.guava"    % "guava"                  % v.guavaVersion```

   *SCROLL* uses Guava Graphs to store the role-playing relationships (see e.g., [RoleGraph.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/graph/RoleGraph.scala)).

 - ```"com.typesafe.akka"   %% "akka-actor"            % v.akkaVersion```

   Akka Finite State Machines are used to implement Role-playing Automatons (see [RolePlayingAutomaton.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/rpa/RolePlayingAutomaton.scala)).

 - ```"org.choco-solver"    % "choco-solver"           % v.chocoVersion```

   This SAT Solver is used to check Role-Group constraints (see [RoleGroupsApi.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/support/RoleGroupsApi.scala)).

 - ```"org.scala-lang"      % "scala-reflect"          % scalaVersion.value```

   Used for all the reflection magic to find role methods / fields (see e.g., [ReflectiveHelper.scala](https://github.com/max-leuthaeuser/SCROLL/blob/master/core/src/main/scala/scroll/internal/util/ReflectiveHelper.scala)).

 - ```"org.eclipse.emf"     % "org.eclipse.emf.common" % v.emfcommonVersion```
 - ```"org.eclipse.emf"     % "org.eclipse.emf.ecore"  % v.emfecoreVersion```
 - ```"org.eclipse.uml2"    % "org.eclipse.uml2.uml"   % v.umlVersion```

   The above three dependencies are used to import and check [FRaMED](https://github.com/leondart/FRaMED) Ecore models for wellformedness (see the [formal package](https://github.com/max-leuthaeuser/SCROLL/tree/master/core/src/main/scala/scroll/internal/formal)).

 - ```"org.scalatest"       %% "scalatest"             % v.scalatestVersion    % "test"```

   Used for all *SCROLL* unit tests (see the [tests package](https://github.com/max-leuthaeuser/SCROLL/tree/master/tests/src/test/scala/scroll/tests)).

 - ```"pl.project13.scala"  % "sbt-jmh"                % "0.2.27"```

   Used for *SCROLL* benchmarks (see the [benchmarks package](https://github.com/max-leuthaeuser/SCROLL/tree/master/benchmark/src/main/scala/scroll/benchmarks)).

## Updating Dependencies ##

[sbt-updates](https://github.com/rtimush/sbt-updates) might help.

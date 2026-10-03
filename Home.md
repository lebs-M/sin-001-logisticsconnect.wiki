# Welcome to the sin-001-logisticsconnect wiki!
---------------------
Purpose ->    Engineering documentation for the LogisticsConnect services. This page
              describes what the system does, how it is structured, and why each
              design choice was made. For work tracking see Projects - LogisticsConnect Taskboard

Audience ->  Anyone picking up the project cold, plus reviewers assessing the
             design decisions.

Scope ->    All four stages, in build order.

HOW TO READ THIS PAGE
---------------------
Each stage carries a status marker. Do not treat a [PLANNED] section as a
description of working code - it records design intent captured before
implementation, and is expected to be corrected once the stage is built.

  [BUILT]    ->  Implemented and covered by passing tests.

  [PARTIAL]  ->  Partly implemented; gaps are listed explicitly.

  [PLANNED]  ->  Not implemented. Design intent only.

  [STRETCH]  ->  Optional goal, explicitly not required.

Stage 1 is [PARTIAL]. 
Stages 2-4 are [PLANNED].


TABLE OF CONTENTS
-----------------
  1.  Project overview
  2.  Architecture at a glance
  3.  Stage 1 - Clean hubs-global.csv             [PARTIAL]
  4.  Stage 2 - Wire up the REST services         [PLANNED]
  5.  Stage 3 - Decouple with the MQ topic        [PLANNED]
  6.  Stage 4 - AlertBot                          [STRETCH]
  7.  Cross-cutting conventions
  8.  Tradeoffs and open decisions
  9.  Domain glossary
  10. How to work on this project


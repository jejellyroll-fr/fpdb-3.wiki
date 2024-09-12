a Gitflow-inspired struture, for better collaboration

Main branch (main) :

Contains only stable, production-ready code
Used for releases

Development branch (dev) :

Main branch for ongoing development
All other branches derive from it and are merged with it

Feature branches :

Created from the dev branch
Named feature/feature-name
Merged into dev once completed

Hotfix/ branches:

Created from main to quickly fix critical production bugs
Merged into main and dev

Bugfix/ branches:

Created from dev to fix non-critical bugs
Merged into dev

Release branches (release/) :

Created from dev when a version is ready for release
Enables final tests and adjustments to be made before merging into main
# Design decisions
This page holds information on several design decisions we made during developing SquidWord. This should help you in times where you are questioning why certain things have been made the way they are.

## Export strategy
We chose to use the strategy pattern for exporting documents as this is a convenient way of handling different ways of exporting. It also a common way to use the strategy pattern for export functionalities.

## File import
Currently we don't make use of the strategy pattern for importing files. The reason is that there are currently only two different ways of importing. Following the XP/Triangulate patterns one should only implement a full strategy pattern when using three or more different ways of importing to avoid unnecessary overhead.
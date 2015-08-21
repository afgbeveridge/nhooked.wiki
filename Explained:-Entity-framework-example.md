# Overview
There is a simple entity framework (EF) example included in the examples project, that uses AutoMapper for simple mapping, and Castle Windsor and NLogger implementations of NHooked interfaces. This page just highlights some important points, and may be (but hopefully is not) out of date with respect to repo source.

## AutoMapper initialization
Almost the first line:
    MappingInitializer.Execute();
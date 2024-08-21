# Compiling Errors

- Q: I'm trying to compile, but I get an error about the initGL field having less visibility in FlxRuntimeShader.hx, what do I do?
- A: Search for initGL in the specified file, and change the override function visibility from "private" to "public".
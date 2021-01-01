``` java
[initValues]
modules_dir = modules/
scripts_dir = scripts/
logger_dir = logging/

[pythonExample]
name = pythonExample
file = singleFile/python/singleFilePythonExample.py
interpreter = python
type = single
parameter = someFile.txt okay


[mavenProjectModule]
name = mavenProjectModule
file = projects/mavenExampleProject
compiler = java -jar
type = project
communication = none
parameter = none
build = mvn install
target = target/mavenExampleProject-0.1.jar

[javaSingleFileExample]
name = javaSingleFileExample
file = singleFile/java/SingleClassModuleExample.java
compiler = java
type = single
communication = socket
port = 9000
parameter = file:file name:JavaTestProcess port:9000

[CProgramFileExample]
name = cProgram
file = singleFile/C
compiler = ./testExecutable
type = project
communication = none
parameter = none
build = gcc -o testExecutable c-test.c


;; [module]
;; name = processName (needed)
;; file = fileName (needed)
;; type = single/project/script (needed)
;; communication = none/socket (only needed if not script)

;; port = any int (only needed if communication socket)

;; interpreter = system interpreter (python/bash/...)
;; compiler = system compiler (java/...)
;; (either needed)

;; (optional)
;; parameter = any
;; build = mvn install, gcc -o , ... (only if type = project, then needed)
;; target = target/file.jar (only if type = project, then needed) 
```
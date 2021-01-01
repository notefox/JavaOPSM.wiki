``` ini
[javaSingleFileExample]
name = javaSingleFileExample
file = code.java
compiler = java
type = single
communication = none
parameter = any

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
;; build = mvn install, gcc -o output_file, ... (only if type = project, then needed)
;; target = executable_file (only if type = project, then needed) 
```
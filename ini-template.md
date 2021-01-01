``` java
[initValues]
modules_dir = modules/
scripts_dir = scripts/
logger_dir = logging/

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
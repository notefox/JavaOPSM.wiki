``` ini
[initValues]
modules_dir = modules/
scripts_dir = scripts/
logger_dir = logging/


;; [module]
;; name = processName (needed)
;; file = fileName (needed)
;; type = single/precompile/script (needed)
;; communication = none/socket (only needed if not script)

;; port = any int (only needed if communication socket)

;; interpreter = system interpreter (python/bash/...)
;; compiler = system compiler (java/...)
;; (either needed)

;; (optional)
;; parameter = any
;; build = mvn install, gcc -o output_file, ... (only if type = project, then needed)
;; target = executable_file (only if type = project, then needed) 
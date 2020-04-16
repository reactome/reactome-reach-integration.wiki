# REACH Server Setup

## Installation and Configuration

Clone REACH into target directory. The examples in this document use `/ssd/d1/reach-integration/reach` as the directory, but any other one is suitable.

```sh
git clone https://github.com/clulab/reach /ssd/d1/reach-integration/reach
```

Create root directory, papers, and output directories.

```sh
rootDir=/ssd/d1/reach-integration/reach-to-fries/current/reach
mkdir -p $rootDir/{papers,output}
```

Edit `main/src/main/resources/application.conf`

1) Set `rootDir` to the directory that will hold the `papers` and `output` directories.
2) Limit output types to `fries`.
3) Increase number of threads used to process the papers (the `RWS00061` server has 8 cores, so 4 threads is suitable by removing 4 cores for other processes).

```diff
diff --git a/main/src/main/resources/application.conf b/main/src/main/resources/application.conf
index efecbd902..e3c2cece2 100644
--- a/main/src/main/resources/application.conf
+++ b/main/src/main/resources/application.conf
@@ -4,7 +4,7 @@

 # Default top-level root directory for input and output files and subdirectories.
 # All other paths are based on this path but any or all can be changed individually:
-rootDir = ${user.home}/Documents/reach
+rootDir = /ssd/d1/reach-integration/reach-to-fries/current/reach

 # this is where the brat standoff and text files are dumped
 # if this directory does not exist it will be created
@@ -35,10 +35,10 @@ ignoreSections = ["references", "materials", "materials|methods", "methods", "su
 # "fries" (multiple JSON files per paper)
 # "serial-json" (JSON serialization of mentions data structures. LARGE output!)
 # "text" (non-JSON textual format)
-outputTypes = ["fries", "arizona", "cmu"]
+outputTypes = "fries"

 # number of simultaneous threads to use for parallelization
-threadLimit = 2
+threadLimit = 4

 # verbose logging
# remember to set this false in a production environment to control the output
 verbose = true
```


# Quick Start Guide

### Software required to run lib-face

* [The GNU C & C++ Compilers](http://gcc.gnu.org/)

### Download (and extract) lib-face

    $> wget "https://github.com/dhruvbird/lib-face/tarball/master"
    $> tar -zvxf dhruvbird-lib-face-(some-number).tar
    $> cd dhruvbird-lib-face-(some-number)

or from the [github](https://github.com/dhruvbird/lib-face) repository

    $> git clone git://github.com/dhruvbird/lib-face.git
    $> cd lib-face

### Compile lib-face

    $> make

### Start lib-face

    $> ./lib-face

That's it!!

### Input data file format

Your input data file should be a text file containing separate lines for each phrase you want auto-completion on. Each line should be formatted as:

    FREQUENCY_COUNT\tPHRASE\tSNIPPET\n

The last component (\tSNIPPET) is optional and may be skipped.

For example (shows lines with and without the SNIPPET):

    10        hello world        
    15        How I met your mother
    21        How do you do?            Not an answer
    9         Great Days ahead          Show in blue background

The importer will convert every phrase (not snippet) to lowercase. Your input text file should be utf8 encoded.

### Important URLs

You will mainly use the following URLs:

1.  The import URL: http://localhost:6767/face/import/?file=PATH_TO_INPUT_FILE

    This will import everything in the file at PATH_TO_INPUT_FILE into the currently running lib-face instance's memory.

    * **Selecting the file to import:** The **file=PATH_TO_INPUT_FILE** parameter controls which file to import data from.

    * **Importing Sorted Files:** You may also import a pre-sorted file and hint to lib-face that the file is sorted using the **sorted=1** query parameter. Importing sorted files is much (up to 4x faster) faster than importing files that are not sorted.

        Example of importing a sorted file: http://localhost:6767/face/import/?file=PATH_TO_INPUT_FILE&sorted=1

    * **Limiting Lines Imported:** If you only want to import the first **N** lines of the input file, you can also pass in a **limit=N** GET parameter.

        Example of importing only up to the first 10 lines of an unsorted file: http://localhost:6767/face/import/?file=PATH_TO_INPUT_FILE&limit=10

2.  The query URL: http://localhost:6767/face/suggest/?q=PREFIX&n=LIMIT&callback=CB

    * **Setting the query prefix:** The query prefix can be set by passing **q=PREFIX** as the query parameter.

    * **Limiting the result set:** The n=LIMIT is optional and the maximum value you can supply is 32. If you specify a number greater than 32, you will receive only up to 32 results. This behaviour can be changed by modifying the handler's code. The return value is JSON formatted.

    * **Passing a callback for JSONP:** You may also optionally pass a **callback=CB** parameter which treats the request as a JSONP request and wraps the output in the callback named **CB**.

3.  The export URL: http://localhost:6767/face/export/?file=PATH_TO_INPUT_FILE

    Exports the in-memory data store to the file specified by the file= parameter. This file is written sorted so that you can import it using the sorted file import command.

4.  The status URL: http://localhost:6767/face/stats/

    Displays various stats such as the current up time, number of items in the data store and the number of queries handled.

### Command line options

You can import files and change the port on which lib-face listens for new HTTP connections using the optional command like arguments:

```
-h, --help           This screen
-f, --file=PATH      Path of the file containing the phrases
-p, --port=PORT      TCP port on which to start lib-face (default: 6767)
-s, --sorted         If specified, the input file (PATH) is assumed to be sorted by phrase
```

### Compilation Options

You can pass compiler options to make using the **COPT** variable.

1. **RMQ=`[SparseTable|SegmentTree`]**: The default is SegmentTree. This governs the Range Max. Query data structure to use. SegmentTree uses less memory O(n) but the query cost is O(log n). SparseTable uses more memory O(n log n) but the query cost is constant O(1). You can read more about Segment Trees and Sparse Tables for RMQ [here](http://community.topcoder.com/tc?module=Static&d1=tutorials&d2=lowestCommonAncestor).

2. **NMAX=N**: This regulates the maximum number of results every returned to a query. The default value is 32. This parameter is mainly a security measure to prevent attackers from requesting very large result sets.

3. **INPUT_LINE_SIZE=N**: The maximum length of a line expected to be seen in the input file. lib-face internally uses an FSM (Finite State Automata) to parse input lines. If any line in your input file is greater than this, then lib-face will either crash or you will get undefined behaviour. Please set this value carefully. The default is 8192.

You can pass these options to make as:
    make COPT="-DRMQ=SegmentTree -DNMAX=40"




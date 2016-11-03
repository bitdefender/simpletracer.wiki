The tracer.simple can trace small binary payloads. Below is an explanation of the main functionality.

## Tracing mode ##
The tracing mode can be either inprocess or extern. Inprocess tracing involves loading a shared object as payload while extern execution involves creating a separate process.

Specifiy inprocess tracing with the ```--inprocess``` command line option. Extern tracing is **not** supported at this time, but will be specified with the ```--extern``` option. Obviously, these options are mutually exclusive.

## Tracing output ##
The execution trace is written to a file. You can specify the file using the ```-o|--outfile``` command line option. If left unspecified the trace is written to the ```trace.simple.out``` file.

## Tracing payload ##
The payload needs to be specified in the form of a shared object (.so/ELF on linux, .dll/PE on Windows). You can control the payload using the ```-p|--payload``` command line argument.

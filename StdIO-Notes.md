# StdIO Class Notes

Contemplating a `StdIO` class for Task Console to handle standard input/output 
text files/streams represented by `stdin`, `stdout`, `stderr`, `cin`, `cout`, `cerr`, and `clog`.
We will try to bring some of the c++ c* stream functionality using 
c standard library std* `FILE*` handles via Qt's `QFile(FILE *)` mechanism.

## Standard Streams

### out

Normal program output. Buffered where appropriate.

### err

Error output. Non-buffered, i.e. output as soon as received and possible.

### log

Logging output with different log levels. 
Buffered at lower levels and non-buffered at higher levels.

### in

User input as strings or characters.

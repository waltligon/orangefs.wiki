Flow buffers are part of the flow protocol system. They are used to
store data that is either ready to send or has just been received. The
size of the flow buffer controls the amount of data that is
sent/received in one particular send call. When the data is received by
the server, the intention is to write that data to disk, and the size of
the write (pwrite() system call) will be the size of this flow buffer.
Conversely, when the client is expecting data, the server will issue a
pread() using a buffer that is the size given for the flow buffer and
send that amount of data.

The default size of the flow buffer is 256k, but the size can be
modified in the fs.conf file using FlowBufferSizeBytes. In most systems,
256k is adequate; however, best practice is to set the buffer flow size
equal to the stripe size, if the stripe size is larger than 256k and
your network configuration can support it.

Need info here about the number of flow buffers......

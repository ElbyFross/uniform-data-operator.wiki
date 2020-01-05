# Remarks
One of the core part is the async handler that manage binary streams. It provides auto split data on the packages before streaming and controls them receiving by other client by automatic exchanging of system messeges. That prevent freezing of the app because big data handled by parts.

**Example:** The [Doloro Networking Framework (DNF)](https://github.com/ElbyFross/doloro-networking-framework) use the **StreamHandler** features for exchanging a data between a server and clients.

* The API available via the `UniformDataOperator.Binary.IO.StreamHandler` static class.
* Has two modes of trasmission: **One way** and **Duplex**. 
    * Duplex transmission requires two way stream chanel and sends next package only when client informs server that a previous one received. 
    * One way transmission suitable for cases when server don't know about client state. Into that mode the server just wait a safe time before sending a next package. This mode not guarantee that the client received all the data. The client should detect indexes of a skipped packages and request them from server repeatedly.
* The index of current package encoded into the first **4 bytes** of the package. Convert it back via the `BitConverter.ToInt32(HEADER)`, where `HEADER` is a 4 bytes array.


# Examples
## MemoryStream data exchange
The following example demonstrates a data exchange via the binary stream.

#### C#
```
// Starting a memory stream.
var stream = new MemoryStream();
            
// An async task that handles a data receiving.
var reading = new Task(async delegate ()
{
    try
    {
        // Array that will contain binary data.
        byte[] data = null;

        // Wating for a data.
        while (data == null)
        {
            // Trying to receive a data.
            data = await StreamHandler.StreamReaderAsync(stream);
        }

        // Converting the string from the binary format to the normal.
        var receivedMessage = BinaryHandler.FromByteArray<string>(data);
    }
    catch (Exception ex)
    {
        // Handle errors here.
    }
});

// An async task that handles information sending.            
var writing = new Task(async delegate ()
{
    // Converting message to the binary format.
    var sharingData = BinaryHandler.ToByteArray("Sample messge");

    // Sending the data to the client.
    await StreamHandler.StreamWriterAsync(
        stream,
        StreamChanelMode.Duplex,
        sharingData);
});

//  Starting the async tasks.
reading.Start();
writing.Start();
```

## Named pipes data exchange
The following example demonstrates a `string` data exchange between a `NamedPipeClientStream` instance and a `NamedPipeServerStream` instance.

#### C#
```
// Creating a server and client handlers.
var client = new System.IO.Pipes.NamedPipeClientStream("TESTPIPE");
var server = new System.IO.Pipes.NamedPipeServerStream("TESTPIPE");

// An async task that will handles the client side.
var reading = new Task(async delegate ()
{
    // Waiting to server connection.
    await client.ConnectAsync();

    try
    {
        // Data to message format.
        string receivedMessage = await StreamHandler.StreamReaderAsync<string>(client);
    }
    catch (Exception ex)
    {
        // Handle errors here.
    }
});

// An async task that will handles the server side.
var writing = new Task(async delegate ()
{
    // Waiting for client.
    await server.WaitForConnectionAsync();

    try
    {
        // Sending the message to the stream.
        await StreamHandler.StreamWriterAsync(server, STRING_MESSAGE);
    }
    catch (Exception ex)
    {
        // Handle errors here.
    }
});

//  Starting the async tasks.
reading.Start();
writing.Start();
```

The `STRING_MESSAGE` is a some string message.


# Links 
### Projects
* [Tests](https://github.com/ElbyFross/uniform-data-operator/blob/master/Tests/BaseTests/Binary/BinaryHandlerTests.cs)

### Related pages
* [BinaryHandler](https://github.com/ElbyFross/uniform-data-operator/wiki/BinaryHandler)
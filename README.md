# @net/socket2

**Raw socket configuration API for Zeta**

Create, bind, connect, listen, and accept sockets. Maps to the Zeta runtime's
network abstraction layer, providing cross-platform raw socket access.

## Usage

```zeta
const socket2 = @import("@net/socket2");

// Create a TCP socket
const sock = try socket2.Socket.new(.ipv4, .stream, .None);
defer sock.close();

// Bind and listen (server)
try sock.bind(.{ .ipv4 = .{ .address = .{ 0, 0, 0, 0 }, .port = 8080 } });
try sock.listen(128);

// Accept a connection (server)
const client = try sock.accept();
defer client.close();
var buf: [4096]u8 = undefined;
const n = try client.recv(buf[0..]);

// Connect to a remote (client)
try sock.connect(.{ .ipv4 = .{ .address = .{ 127, 0, 0, 1 }, .port = 8080 } });
const sent = try sock.send("hello");
```

## Types

| Type | Description |
|------|-------------|
| `Socket` | Raw socket descriptor |
| `Domain` | Address family (IPv4, IPv6, Unix) |
| `Type` | Socket type (Stream, Datagram, Raw) |
| `Protocol` | Protocol number |
| `SockAddr` | Socket address (IPv4 or IPv6) |

## License

MIT — see LICENSE

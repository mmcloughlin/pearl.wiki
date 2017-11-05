The handshake flow is as follows.

![handshake flow](img/handshake.png)

https://github.com/torproject/torspec/blob/f66d1826c0b32d307898bba081dbf8ef598d4037/tor-spec.txt#L257-L263

```
   The initiator then sends a VERSIONS cell to the responder, which then
   replies with a VERSIONS cell; they have then negotiated a Tor
   protocol version.  Assuming that the version they negotiate is 3 or higher
   (the only ones specified for use with this handshake right now), the
   responder sends a CERTS cell, an AUTH_CHALLENGE cell, and a NETINFO
   cell to the initiator, which may send either CERTS, AUTHENTICATE,
   NETINFO if it wants to authenticate, or just NETINFO if it does not.
```

This was not initially clear to me, but it seems clients may decide to skip
this part of the handshake. This is confirmed in the source code:

https://github.com/torproject/tor/blob/f755f9b9e67232d9d39682cbcdf4433ac738e17a/src/or/channeltls.c#L2125-L2136

```c
log_info(LD_HANDSHAKE,
         "Got some good certificates from %s:%d: Authenticated it with "
         "RSA%s",
         safe_str(chan->conn->base_.address), chan->conn->base_.port,
         checked_ed_id ? " and Ed25519" : "");


if (!public_server_mode(get_options())) {
  /* If we initiated the connection and we are not a public server, we
   * aren't planning to authenticate at all.  At this point we know who we
   * are talking to, so we can just send a netinfo now. */
  send_netinfo = 1;
}
```

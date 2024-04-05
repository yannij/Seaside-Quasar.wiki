## How to use haproxy stick-table for Seaside session (i.e. _s)

From Discord/Pharo/Seaside (Jan 7, 2023)...

I think I understand it now. I believe none of these redirect approaches will ever work. What has to happen is that on the initial request/response, haproxy needs to be told how to find the same backend server that was initially chosen. I got it to work by setting a header in the initial response:

    initialRequest: aRequest
      super initialRequest: aRequest.
      self requestContext response
        headerAt: 'Ssid'
        put: self session key.

That header is passed to haproxy through configuration to pull it out of the response:

    backend www-backend
      balance roundrobin
      stick-table type string size 5000k expire 30m
      stick on urlp(_s)
      stick store-response res.fhdr(Ssid)

### Sequence Diagram
![image](https://github.com/yannij/Seaside-Quasar/assets/12106900/1fc7f710-852b-49ae-b1cc-8b1bf8308cb3)


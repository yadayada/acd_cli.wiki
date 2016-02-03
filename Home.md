Welcome to the acd_cli wiki!

#### Proxy Support

Acd_cli uses [Requests library](https://github.com/kennethreitz/requests) as pointed out in the [setup guide](https://github.com/yadayada/acd_cli/blob/master/docs/setup.rst), so you don't need a full-fledged MITM HTTPS proxy such as [squid](http://www.squid-cache.org/). An HTTP proxy that supports CONNECT method will do. Try [tinyproxy](https://tinyproxy.github.io/) if you are not sure what to use.

For example:

```
export HTTPS_PROXY="http://1.2.3.4:8888/"
```
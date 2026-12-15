# nginx-proxyrealip

When a connection comes from a trusted proxy, `ngx_http_proxyrealip_module` sets `$remote_addr` and `$remote_port` to the source address and port from the PROXY protocol header. For example, when nginx sits behind an HTTP proxy and a TCP load balancer, the load balancer sends the HTTP proxy's address using the PROXY protocol, and the HTTP proxy sends the client's address in an HTTP header. nginx checks the trusted source for each address separately.

## Example configuration

In this example, nginx accepts a connection from the TCP load balancer at `192.0.2.10`. The load balancer sends the HTTP proxy's address, `198.51.100.20`, in the PROXY protocol header. The HTTP proxy sets the `X-Real-IP` header to the client's address.

![A request passes through the CDN and TCP load balancer to nginx, where proxyrealip sets the CDN address and realip restores the client address.](doc/proxyrealip-flow.svg)

```nginx
http {
    server {
        listen 8080 proxy_protocol;

        # Trust the TCP load balancer to supply the PROXY protocol source address.
        set_proxyrealip_real_ip_from 192.0.2.10;

        # Trust the HTTP proxy to supply X-Real-IP.
        set_real_ip_from 198.51.100.20;
        real_ip_header X-Real-IP;
    }
}
```

If the HTTP proxy sends `X-Real-IP: 203.0.113.42`, the access log can record both the client address (`$remote_addr`, now `203.0.113.42`) and the TCP load balancer's address (`$proxyrealip_remote_addr`, still `192.0.2.10`).

## Building nginx

**At build time, you must list `nginx-proxyrealip` after `ngx_http_realip_module` so that `nginx-proxyrealip` runs first when nginx processes a request.** In the `POST_READ` and `PREACCESS` phases, nginx calls handlers in reverse registration order. This lets the standard realip module check the HTTP proxy address supplied by the load balancer. [Handler ordering in the nginx source](https://github.com/nginx/nginx/blob/master/src/http/ngx_http.c#L512-L519).

### Static module

To build nginx with the module linked statically, run the following commands from the unpacked nginx source directory. Replace the `--add-module` path with the path to the directory in this repository that contains the `config` file.

```sh
./configure \
    --with-http_realip_module \
    --add-module=/path/to/nginx-proxyrealip
make
```

The resulting binary is `objs/nginx`. You can check the module order as soon as `./configure` completes.

```sh
grep -nE '&ngx_http_(realip|proxyrealip)_module,' objs/ngx_modules.c
```

The first matching line must contain `&ngx_http_realip_module` and the second must contain `&ngx_http_proxyrealip_module`.

### Dynamic module

To build the module for an existing nginx installation, use the source for the same nginx version and compatible configure options. Check `nginx -V` for the installed version and build options, including `--with-compat` if enabled. The example assumes nginx already includes `ngx_http_realip_module`.

```sh
./configure \
    --with-http_realip_module \
    --add-dynamic-module=/path/to/nginx-proxyrealip
make modules
```

Copy `objs/ngx_http_proxyrealip_module.so` to the nginx modules directory. Add the following line at the top of `nginx.conf`, before the `events` and `http` blocks. Adjust the path if your modules directory differs from the default. [nginx load_module documentation](https://nginx.org/en/docs/ngx_core_module.html#load_module).

```nginx
load_module modules/ngx_http_proxyrealip_module.so;
```

nginx registers this dynamic module after the built-in realip module, so the proxyrealip handler runs first. Run `nginx -t` to verify that nginx can load the module and parse the configuration.

## The `set_proxyrealip_real_ip_from` directive

```nginx
set_proxyrealip_real_ip_from address;
```

This directive specifies a trusted source of PROXY protocol headers. It takes one argument, which can be an IP address, a network in CIDR notation, a hostname, or `unix:` to trust all connections over Unix domain sockets. nginx resolves hostnames when it reads the configuration. Repeat the directive to trust multiple sources.

You can use this directive in an `http`, `server`, or `location` block. The list of trusted sources is empty by default. A nested block inherits its parent's list unless it defines its own trusted sources. To accept the PROXY protocol on a listening socket, add the `proxy_protocol` parameter to the `listen` directive.

## Variables

- `$proxyrealip_remote_addr` holds the peer address as it was before the module applied the PROXY protocol header.
- `$proxyrealip_remote_port` holds the corresponding peer port as a decimal number. Its value is an empty string if the port is unavailable or zero.

If the module skips the substitution, the variables return the connection's current peer address and port.

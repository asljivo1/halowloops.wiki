# Installation instructions for CoAP support

To use the libcoap C library within ns-3, i.e. use CoapClient and CoapServer objects within ns-3, it is neccessary to use the libcoap library version from https://github.com/asljivo1/libcoap.git where sockets from the library and ns-3 are connected. 

To install libcoap library, follow the instructions below:

1. Install dependencies:

 ```sudo apt-get -y install autoconf
    sudo apt-get -y install automake
    sudo apt-get -y install libtool
    sudo apt-get -y install asciidoc
```
2. Install libcoap

 ```git clone https://github.com/asljivo1/libcoap
    cd libcoap
    sudo ./autogen.sh
    sudo ./configure
    sudo make
    sudo make install
    sudo ldconfig
```
Files `libcoap-1.so`, `libcoap-1.so.0`, `libcoap-1.la`, `libcoap-1.a` and `libcoap-1.so.0.0.0` should exist now in the `/usr/local/lib/` directory.

3. Set libcoap compile flags in ns-3 ins `src/applications/wscript`
   In `src/applications/wscript`, add:
```
    def configure(conf):
        conf.env['ENABLE_FDNETDEV'] = False

        # set libcoap compile flags
        conf.env.append_value('CXXFLAGS', '-DWITH_POSIX=1') #conf.env.append_value('CXXFLAGS', '-DWITH_POSIX=1 -DWITH_NS3=1' )
        conf.env['coap-1'] = conf.check(mandatory = True, lib = 'coap-1', uselib_store='COAP-1')

        have_libcoap = conf.check_nonfatal(header_name='coap/coap.h',
            define_name = 'HAVE_LIBCOAP',
            use='COAP-1')

        if conf.env['ENABLE_THREADING']:
            # Check for system dependencies
            have_sysioctl = conf.check_nonfatal(header_name='sys/ioctl.h', define_name = 'HAVE_SYS_IOCTL_H')
            have_netif =  conf.check_nonfatal(header_name='net/if.h', define_name = 'HAVE_IF_NETS_H')

            # Enable the FdNetDevice module.
            # Besides threading support, we also require ethernet.h
            conf.env['ENABLE_FDNETDEV'] = conf.check_nonfatal(header_name='net/ethernet.h',
                                                          define_name='HAVE_NET_ETHERNET_H')
 ```
   In function `build(bld)`, under line `module = bld.create_ns3_module('applications', ['internet', 'config-store','stats'])` add:
```
    if bld.env['coap-1']:
        module.use.extend(['COAP-1'])
```
   In function `build(bld)`, add the following entries to the list `module.source`: `'model/coap-pdu.cc', 'model/coap-client.cc', 'model/coap-server.cc', 'model/coap-trace-client.cc', 'helper/coap-client-server-helper.cc'`.
   In function `build(bld)`, add the following entries to the list `headers.source`: `'model/coap-pdu.h', 'model/coap-client.h', 'model/coap-server.h', 'model/coap-trace-client.h', 'helper/coap-client-server-helper.h'`.
   In function `build(bld)`, under the list `headers.source`, add:
```
    module.env.append_value("CXXFLAGS", "-I/usr/local/include")  
    module.env.append_value("LINKFLAGS", ["-L/usr/local/lib"]) 
    module.env.append_value("LIB", ["coap-1"])
 ```   
It is neccessary to configure ns-3 aftere these changes using the following command:

    `CXXFLAGS="-std=c++11" ./waf configure --build-profile=optimized --disable-examples --disable-tests`

Build the project using the command `./waf`
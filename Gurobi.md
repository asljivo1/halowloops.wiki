Gurobi solver can be used to solve (Mixed) Integer Linear Programming problems in ns-3. This wiki outlines how to integrate Gurobi C++ library into ns-3.

1. Download Gurobi from https://www.gurobi.com/downloads/gurobi-software/ 

    ```wget "https://packages.gurobi.com/9.0/gurobi9.0.0_linux64.tar.gz"```

2. Extract

    ```tar -xvzf gurobi9.0.0_linux64.tar.gz```

3. Append the following lines to `$HOME/.bashrc` file:

    ``` 
    export GUROBI_HOME="${HOME}/gurobi900/linux64"
    export PATH="${PATH}:${GUROBI_HOME}/bin"
    export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
    export GRB_LICENSE_FILE="$HOME/gurobi.lic"
    ```

4. Run `source $HOME/.bashrc`

5. Get Gurobi licence key via their website and run

    ```
    cd gurobi900/linux64/
    grbgetkey <KEY>
    ```
   When prompted "In which directory would you like to store the Gurobi license key file?", hit enter.

6. If you use Gurobi version 8.1.1 or older, in `$HOME/gurobi811/linux64/src/build` directory edit `Makefile` to include the compile flag `-fPIC` to create a shared object.  Gurobi version 9.0 includes this flag by default, so there is no need to add it manually.

    ```C++FLAGS = -m64 -O -fPIC```

7. Make the library (if you edited the `Makefile`) and copy the library files to the destinations as follows:

    ```
    make
    sudo cp $HOME/gurobi900/linux64/src/build/libgurobi_c++.a /usr/local/lib/
    sudo cp $HOME/gurobi900/linux64/lib/libgurobi90.so /usr/local/lib/
    sudo cp $HOME/gurobi900/linux64/include/gurobi_c++.h /usr/local/include/
    sudo cp $HOME/gurobi900/linux64/include/gurobi_c.h /usr/local/include/
    ```

8. In ns-3, edit `src/wscript`. In function `configure(conf)` after `conf.env.append_value(‘NS3_MODULE_PATH’, blddir)` add the following lines:

    ```
    conf.env.append_value(‘SHLIB_MARKER’, ‘-Wl,--no-as-needed,-lglpk,-lm,-lgurobi_c++,-lgurobi90’)
    conf.env[‘gurobi’] = conf.check(mandatory = True, lib = ‘gurobi_c++’, uselib_store=’gurobi’)
    have_gurobi = conf.check_nonfatal(header_name=’gurobi_c++.h’, define_name = ‘HAVE_GUROBI’, use=’gurobi’)
    ```

9. Install glpk if not installed with:

    ```
    sudo apt-get -y install glpk-utils libglpk-dev glpk-doc python-glpk
    ```

10. Configure and build the ns-3 project with

    ```
    CXXFLAGS=”-std=c++11 –O0 –ggdb –g3” ./waf configure –build-profile=debug –disaable-examples –disable-tests
    ./waf
    ```

Note that when using both Gurobi and Coap, first link the CoAP library, configure and build the project. Then, add the Gurobi library using the 10 steps above, configure and build again. If both are linked in parallel, some errors might arrise.
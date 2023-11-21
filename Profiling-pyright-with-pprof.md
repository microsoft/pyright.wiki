## Other profilers
If you're interested in profiling Pyright to see what is taking so long, there's a number of options to do so:

- [VS Code builtin profiling](https://code.visualstudio.com/docs/nodejs/profiling)
- [Node js builtin profiling](https://nodejs.org/en/docs/guides/simple-profiling)
- [Using performance.now for instrumentation](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now#examples)

## PProf
But there was one way that does a lot of the heavy lifting for you - [Pprof](https://github.com/google/pprof-nodejs). 

PProf is a [sampling profiler](https://en.wikipedia.org/wiki/Profiling_(computer_programming)#Statistical_profilers) that interrupts your code at set intervals and gathers callstacks. This set of callstacks is then gathered up into a gzip file that can be used to display some very useful information. 

### Installation (ubuntu)

You can follow the directions listed for [Pprof](https://github.com/google/pprof-nodejs), but to simplify here's what I did:

- Install `go` as described here: https://go.dev/doc/install
- `go install github.com/google/pprof@latest`
- `sudo apt install graphviz`
- cd to `packages/pyright`
- run `npm install --save-dev pprof`

### Running with pprof

Assuming you're using the CLI of pyright, this is how I'd run with the profiler.

- `npm run build:cli:dev`
- cd to `packages/pyright`
- `node --require pprof index.js <args to pyright>` 

This is running the packages/pyright/index.js file but force loading the pprof module too.

This should generate a `pprof-profile-<pid>.pb.gz` file in your `packages/pyright` folder. 

### Visualization of results

Once you have a `pprof-profile-<pid>.pb.gz` you can visualize the profile using the `pprof` cli that should have been installed with `go`. For me this CLI was installed at `~/go/bin/pprof`.

To visualize the results run:

- `~/go/bin/pprof -http=: pprof-profile-<pid>.pb.gz`

This should start a webserver that you can launch in the browser (it will output the localhost URI).

### Interpreting results

When you open the web page, you'll get something like so:

![image](https://github.com/microsoft/pyright/assets/19672699/34bf0d26-4133-4f61-a9ee-941168cac1a5)

This shows a graph of all of the major callstacks involved in the profile. A description of that graph is provided in the [pprof docs](https://github.com/google/pprof/blob/main/doc/README.md#graphical-reports).

For me I wanted to know why the [importResolver](https://github.com/microsoft/pyright/blob/main/packages/pyright-internal/src/analyzer/importResolver.ts) was taking so long after some changes I made. Looking at that graph it can be hard to see where `resolveImport` would be:

![image](https://github.com/microsoft/pyright/assets/19672699/a149adba-f33d-4112-b1e5-b50722815e48)

This shows that resolve import took 880ms total time (self time of 7ms) in the entire trace. The next thing I wanted to know was what makes up `resolveImport`?

### Flame Graph

If you select a node in the graph (by clicking on it), you can then use the menu at the top to filter based on that node. 

![image](https://github.com/microsoft/pyright/assets/19672699/5ff1e9fa-a11f-42e9-94cf-1691b09adf50)

Then if you click on flamegraph, it will generate something like this:

![image](https://github.com/microsoft/pyright/assets/19672699/c1b48de9-c580-4df6-a50f-422b0b0e3f62)

This is a reversed set of callstacks that were involved in 'resolveImport'. You can also get to this flamegraph by changing the URI you're looking at to include the search node. Something like: `http://localhost:41475/ui/flamegraph?f=%5EresolveImport%24`

If you scroll down you should be able to find the method you're looking for and underneath it you can see what other functions it called that are taking most of the time. Clicking on one of those nodes resets the flamegraph for just that node when called by the function you originally filtered on. 

I did this for `resolveImportInternal` and generated this:

![image](https://github.com/microsoft/pyright/assets/19672699/a757b125-6b6a-4967-820f-b2ea14b34d0e)

You can see now what functions you might try modifying to speedup `resolveImportInternal`.

In this example the 3 that stood out the most were:

- `_isNativeModuleFileName`
- `fileExistsCached`
- `dirExistsCached`



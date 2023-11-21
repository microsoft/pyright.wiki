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
- `node --require pprof index.js <args to pyright>` <-- This is running the packages/pyright/index.js file but force loading the pprof module too.

This should generate a `pprof-profile-<pid>.pb.gz` file in your `packages/pyright` folder. 

### Visualization of results

Once you have a `pprof-profile-<pid>.pb.gz` you can visualize the profile using the `pprof` cli that should have been installed with `go`. For me this CLI was installed at `~/go/bin/pprof`.

To visualize the results run:

- `~/go/bin/pprof -http=: pprof-profile-<pid>.pb.gz`

This should start a webserver that you can launch in the browser (it will output the localhost URI).

### Interpreting results





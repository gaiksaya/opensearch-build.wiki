
#### Building from Source

```bash
./build.sh manifests/1.3.0/opensearch-1.3.0.yml 
```

This builds OpenSearch 1.3.0 from source, placing the output into `./builds/opensearch`. 

See [build workflow](src/build_workflow) for more information.

#### Assembling a Distribution 

```bash
./assemble.sh builds/opensearch/manifest.yml
```

The assembling step takes output from the build step, installs plugins, and assembles a full distribition into the `dist` folder. 

See [assemble workflow](src/assemble_workflow) for more information.

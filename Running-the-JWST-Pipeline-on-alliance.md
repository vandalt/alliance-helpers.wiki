<!--toc:start-->
- [CRDS Reference Files](#crds-reference-files)
  - [Shared cache](#shared-cache)
  - [No network on compute nodes](#no-network-on-compute-nodes)
    - [Getting reference files](#getting-reference-files)
    - [Running the pipeline](#running-the-pipeline)
<!--toc:end-->

The `jwst` pipeline is available on Alliance, but typically downloads reference files from CRDS at runtime.
Since compute nodes don't have network access on Narval, the main difference from other environments is that we ned to pre-download CRDS reference files.

## CRDS Reference Files

CRDS reference files are required to run the jwst pipeline. This is explained in [the pipeline docs](https://jwst-pipeline.readthedocs.io/en/stable/jwst/user_documentation/reference_files_crds.html).
To run the pipline, you typically only need to set these two environment variables and everything works as expected.
The docs suggest to put something like this in your `~/.bashrc` or `~/.zshrc`

```bash
export CRDS_PATH=$HOME/crds_cache/
export CRDS_SERVER_URL=https://jwst-crds.stsci.edu
```

However, on alliance machines we need to do things slightly differently.

### Shared cache

CRDS files can be quite large, so it is best to share them between users.
If you are part of the `def-rdoyon` group, you can use the following:

```bash
export CRDS_PATH=$HOME/projects/def-rdoyon/shared/package-data/crds_cache/
```

That way, when you download files they will be available for others and vice-versa.

### No network on compute nodes

#### Getting reference files

On `narval`, compute nodes do not have network access.
This means that the pipeline cannot download CRDS reference files at runtime like it normally does, and we need to pre-download them.
We can do this with the `crds` command line tool. It is install as a requirement to the `jwst` Python package, but can also be installed alone `crds`.
In either case, install the package in a [virtual environment](https://docs.alliancecan.ca/wiki/Python#Creating_and_using_a_virtual_environment) and activate it.

Let's say your data files are in `some/directory/` and all have a filename matching the pattern `jw*.fits`.
You can update the fits headers to point to the latest references with the

```bash
crds bestrefs --files some/directory/jw*.fits --update-bestrefs --sync-references=1
```

This will update the fits headers to use the latest best references, and `--sync-refrences=1` will download them to `$CRDS_PATH`.

You can also sync the references in a separate step with

```bash
crds sync --dataset-files some/directory/jw*.fits --fetch-references
```

If you want to download a specific reference file (e.g. `jwst_nircam_sirskernel_0002.asdf`), you can use

```bash
crds sync --files jwst_nircam_sirskernel_0002.asdf
```

#### Running the pipeline

By default, the pipeline tries to connect to CRDS even when there is no network access.
To work around this, set `CRDS_SERVER_URL` to `https://jwst-serverless.stsci.edu`.
We need to do this inside the Python script, and not in our `~/.bashrc` since we want the real server URL when running the `crds` commands above.

```python
def has_network_access(host="8.8.8.8", port=53, timeout=3):
    """
    Check for network access by attempting a quick socket connection.
    Kept here to avoid any imports before settings environment variables

    Coded with copilot.
    """
    try:
        socket.setdefaulttimeout(timeout)
        socket.socket(socket.AF_INET, socket.SOCK_STREAM).connect((host, port))
        return True
    except (socket.error, socket.timeout):
        return False


## NOTE: This must be run before importing the pipeline
if not has_network_access():
    os.environ["CRDS_SERVER_URL"] = "https://jwst-serverless.stsci.edu"
    os.environ["STPIPE_DISABLE_CRDS_STEPPARS"] = "True"
```

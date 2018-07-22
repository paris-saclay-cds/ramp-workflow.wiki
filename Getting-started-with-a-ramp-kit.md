Starting kits in [ramp-kits](https://github.com/ramp-kits) are working workflows and workflow instantiations.  
They work **out of the box** once you have [installed `ramp-workflow`](https://github.com/paris-saclay-cds/ramp-workflow/wiki/Installing-ramp-workflow).

Start by cloning the kit `<ramp_kit_name>` in the repository of your choosing

```bash
$ cd /path/to/your/ramp-kits/directory
$ git clone https://github.com/ramp-kits/<ramp_kit_name>.git
```

install all the required dependencies (2 possibilities)

- with [conda](https://conda.io/miniconda.html) and the `environment.yml` file (preferred method)

   ```bash
   $ cd <ramp_kit_name>
   $ conda env create -f environment.yml  # create the virtual env
   $ source activate <ramp-kit-name>      # activate the virtual env
   ```
- with `pip` and the `requirements.txt` file

   ```bash
   $ cd <ramp_kit_name>
   $ pip install -r requirements.txt
   ```

download the local testing data (if needed)

```bash
$ python download_data.py
```

and test the default submission by running a quick test with the `ramp_test_submission` script

```bash
$ ramp_test_submission --quick-test
```
Starting kits in [ramp-kits](https://github.com/ramp-kits) are meant to work **out of the box**. 

Getting started with a given kit `<ramp_kit_name>` is a quick 4-step process.

### Clone the kit

```bash
$ cd /path/to/your/ramp-kits/directory
$ git clone https://github.com/ramp-kits/<ramp_kit_name>.git
```

### Install dependencies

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

### Download the public data

```bash
$ python download_data.py
```

### Test the execution

```bash
$ ramp_test_submission --quick-test
```
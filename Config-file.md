In order to avoid hard coding commonly used data, or data that may be a security risk (such as filepaths, instrument configurations, etc.), the `jwql` application employs a configuration file to store such information.  The `jwql` code expects this config file to be named `config.json`, and to be placed within the `utils` subpackage in individual clones of the `jwql` repository.  This can be achieved by the following:

1. If you have not yet done so, install the `jwql` package.  See [the installation instructions](https://github.com/spacetelescope/jwql/blob/master/README.md) for further details.
2. Determine the installation location of the package.  You can do this through Python via:

```python
import jwql
print(jwql.__path__)
```

3. Navigate to the `utils/` directory of where the package is installed.
4. Using the template below, create a `config.json` file and save it in the `utils/` directory.

```
{
    "admin_account" : "",
    "auth_mast" : "",
    "connection_string" : "postgresql+psycopg2://username:password@host:port/dbname",
    "client_id" : "",
    "client_secret" : "",
    "filesystem" : "/path/to/filesystem/",
    "jwql_dir" : "/path/to/jwql/",
    "log_dir" : "/path/to/logs/",
    "mast_token" : "",
    "outputs" : "/path/to/outputs/",
    "preview_image_filesystem" : "/path/to/preview_images/",
    "setup_file" : "/path/to/jwql/setup.py",
    "test_data" : "/path/esto/test_data/",
    "test_dir" : "/path/to/test/",
    "thumbnail_filesystem" : "/path/to/thumbnails/"
}
```

Since some of these data contain sensitive information, we do not provide the actual values here.  Please ask a JWQL team member or email jwql@stsci.edu if you need assistance filling out the template.

These data can be accessed in a `jwql` script via the `utils.py` module, for example:

```python
from jwql.utils.utils import get_config
settings = get_config()
connection_string = settings['connection_string']
```

In this case, `settings` is a python `dict` containing the key/value pairs stored in the `config.json` file.

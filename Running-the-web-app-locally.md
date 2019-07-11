If you are developing the JWQL web app, any changes that you make won't appear on the development or production versions of the web page until your changes are merged. In order to see your changes in real time, you need to start a **local server** session on your own machine to render your local web app files.

Follow these steps to get a local server session running:

1. Activate your [`jwql` virtual environment](https://github.com/spacetelescope/jwql#environment-installation):

    ```bash
    source activate jwql
    ```

1. Navigate to the website directory: 

    ```bash
    cd jwql/website/
    ```

1. Start a local server to run the web app:

    ```bash
    python manage.py runserver
    ```

1. View the web app in your browser: http://127.0.0.1:8000

Expert Shortcut
---------------
If you're not thrilled about having to do this every time you want to launch the website, you can add the following alias to your `~/.bash_profile` (be sure to update the path to your JWQL repo):
```bash
alias launch_jwql='source activate jwql; python /path/to/repo/jwql/jwql/website/manage.py runserver'
```
Then, to launch the web app, just type `launch_jwql` in any terminal window. Voilá!
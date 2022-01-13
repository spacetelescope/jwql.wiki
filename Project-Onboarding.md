Welcome to the JWQL project!  This page serves as a one-stop-shop for links to documentation and resources needed to effectively getting started and contributing to the project.  New members of the project should review the following materials (in the recommended order):

1. Review the JWQL repository [README](https://github.com/spacetelescope/jwql/blob/develop/README.md), which covers:
    - [A brief overview of the project](https://github.com/spacetelescope/jwql/blob/develop/README.md#the-jwst-quicklook-application-jwql)
    - [How to install the jwql conda environment and jwql package](https://github.com/spacetelescope/jwql/blob/develop/README.md#installation-for-contributors)
    - [How to perform software contributions](https://github.com/spacetelescope/jwql/blob/develop/README.md#software-contributions)
    - [The jwql Code of Conduct](https://github.com/spacetelescope/jwql/blob/develop/README.md#code-of-conduct)
2. Become familiar with the [jwql Style Guide](https://github.com/spacetelescope/jwql/blob/master/style_guide/README.md)
3. Become familiar with the [git workflow for software contributions](https://github.com/spacetelescope/jwql/wiki/git-&-GitHub-workflow-for-contributing)
4. Become familiar with the [Checklist for Contributors](https://github.com/spacetelescope/jwql/wiki/Checklist-for-Contributors-and-Reviewers-of-Pull-Requests)

Additionally, for those members aiming to contribute to a certain aspect of the project, the following may be helpful:

- Web Application:
    - Review the [presentation on ``django`` web applications](https://github.com/spacetelescope/jwql/blob/develop/presentations/jwql_web_app.pdf)
    - Try to get the [web app running locally](https://github.com/spacetelescope/jwql/wiki/Running-the-web-app-locally)
    - Look over materials in the [`webpage_template` branch](https://github.com/spacetelescope/jwql/blob/webpage-template/WEBPAGE_TEMPLATE.md)
- Database:
    - Become familiar with the [`database_interface.py` module and materials within the `database/` subpackage](https://github.com/spacetelescope/jwql/tree/develop/jwql/database)
- Instrument Monitoring:
    - Check out the [`monitor_template.py` module](https://github.com/spacetelescope/jwql/blob/develop/jwql/utils/monitor_template.py)
    - Review the [instrument monitoring overview innerspace page](https://innerspace.stsci.edu/plugins/servlet/samlsso?redirectTo=%2Fpages%2Fviewpage.action%3FspaceKey%3DJWQLPROJ%26title%3DInstrument%2BMonitor%2BOverview)
    - Become familiar with how to [perform logging](https://github.com/spacetelescope/jwql/wiki/JWQL-Logging-Function:-The-Why's-and-The-How)

#### For JWQL Administrators:

- Add the new member as a collaborator to the `jwql` repository on GitHub
- Add the new member to the `jwql` innerspace space
- Ask ITSD to add the new member to the `jwql_dev` unix group
- Ask ITSD to add the new member to the `jwql-dev-team` and `jwql-users` AD groups
- Ask ITSD to add the new member to the list of sudo-ers for the `jwql` service account on the dev, test, and production servers (if necessary)
- Provide the new member with the paths to the filesystem, preview images, and thumbnails on central storage (for creating the necessary symbolic links for running the web app locally)
- Provide the new member with a copy of the `config.json` file.
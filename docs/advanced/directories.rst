.. _directories:

Organizing snipkits in directories
---------------------------------------

*New in Snipkit 1.7*

Snipkit introduces the ability to organize several templates in one repository or zip file, separating them by directories.
This allows using symlinks for general files.
Here's an example repository demonstrating this feature::

    https://github.com/user/repo-name.git
        ├── directory1-name/
        |   ├── {{snipkit.project_slug}}/
        |   └── snipkit.json
        └── directory2-name/
            ├── {{snipkit.project_slug}}/
            └── snipkit.json

To activate one of templates within a subdirectory, use the ``--directory`` option:

.. code-block:: bash

    snipkit https://github.com/user/repo-name.git --directory="directory1-name"

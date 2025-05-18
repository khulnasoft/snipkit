.. _tutorial2:

==================================
Create a Snipkit From Scratch
==================================

In this tutorial, we are creating `snipkit-website-simple`, a snipkit for generating simple, bare-bones websites.

Step 1: Name Your Snipkit
------------------------------

Create the directory for your snipkit and cd into it:

.. code-block:: bash

    $ mkdir snipkit-website-simple
    $ cd snipkit-website-simple/

Step 2: Create snipkit.json
----------------------------------

`snipkit.json` is a JSON file that contains fields which can be referenced in the snipkit template. For each, default value is defined and user will be prompted for input during snipkit execution. Only mandatory field is `project_slug` and it should comply with package naming conventions defined in `PEP8 Naming Conventions <https://www.python.org/dev/peps/pep-0008/#package-and-module-names>`_ .

.. code-block:: json

    {
      "project_name": "Snipkit Website Simple",
      "project_slug": "{{ snipkit.project_name.lower().replace(' ', '_') }}",
      "author": "Anonymous"
    }


Step 3: Create project_slug Directory
---------------------------------------

Create a directory called `{{ snipkit.project_slug }}`.

This value will be replaced with the repo name of projects that you generate from this snipkit.

Step 4: Create index.html
--------------------------

Inside of `{{ snipkit.project_slug }}`, create `index.html` with following content:

.. code-block:: html

    <!doctype html>
    <html>
        <head>
            <meta charset="utf-8">
            <title>{{ snipkit.project_name }}</title>
        </head>

        <body>
            <h1>{{ snipkit.project_name }}</h1>
            <p>by {{ snipkit.author }}</p>
        </body>
    </html>

Step 5: Pack snipkit into ZIP
----------------------------------
There are many ways to run Snipkit templates, and they are described in details in `Usage chapter <https://snipkit.readthedocs.io/en/latest/usage.html#grab-a-snipkit-template>`_. In this tutorial we are going to ZIP snipkit and then run it for testing.

By running following command `snipkit.zip` will get generated which can be used to run snipkit. Script will generate `snipkit.zip` ZIP file and echo full path to the file.

.. code-block:: bash

   $ (SOURCE_DIR=$(basename $PWD) ZIP=snipkit.zip && # Set variables
   pushd .. && # Set parent directory as working directory
   zip -r $ZIP $SOURCE_DIR --exclude $SOURCE_DIR/$ZIP --quiet && # ZIP snipkit
   mv $ZIP $SOURCE_DIR/$ZIP && # Move ZIP to original directory
   popd && # Restore original work directory
   echo  "Snipkit full path: $PWD/$ZIP")

Step 6: Run snipkit
------------------------
Set your work directory to whatever directory you would like to run snipkit at. Use snipkit full path and run the following command:

.. code-block:: bash

   $ snipkit <replace with Snipkit full path>

You can expect similar output:

.. code-block:: bash

   $ snipkit /Users/admin/snipkit-website-simple/snipkit.zip
   project_name [Snipkit Website Simple]: Test web
   project_slug [test_web]:
   author [Anonymous]: Snipkit Developer

Resulting directory should be inside your work directory with a name that matches `project_slug` you defined. Inside that directory there should be `index.html` with generated source:

.. code-block:: html

    <!doctype html>
    <html>
        <head>
            <meta charset="utf-8">
            <title>Test web</title>
        </head>

        <body>
            <h1>Test web</h1>
            <p>by Snipkit Developer</p>
        </body>
    </html>

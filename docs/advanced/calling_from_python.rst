.. _calling-from-python:

Calling Snipkit Functions From Python
------------------------------------------

You can use Snipkit from Python:

.. code-block:: python

    from snipkit.main import snipkit

    # Create project from the snipkit-pypackage/ template
    snipkit('snipkit-pypackage/')

    # Create project from the snipkit-pypackage.git repo template
    snipkit('https://github.com/audreyfeldroy/snipkit-pypackage.git')

This is useful if, for example, you're writing a web framework and need to provide developers with a tool similar to `django-admin.py startproject` or `npm init`.

See the :ref:`API Reference <apiref>` for more details.

Installation
============

.. _install-requirements:

System Requirements
-------------------

.NET
++++

SCM Backup is written in `.NET <https://dotnet.microsoft.com/en-us/>`_.

The available releases are `framework-dependent deployments <https://docs.microsoft.com/en-us/dotnet/core/deploying/>`_, which means that the same download should work on any Windows, Linux and MacOS machine, as long as the correct .NET version is installed on it.

If it's not on your machine, you can get it from the official download page:

======================================  =================================================================================
SCM Backup version range                .NET version (download link)
======================================  =================================================================================
>= 1.8.0                                `.NET 8.0.x <https://dotnet.microsoft.com/en-us/download/dotnet/8.0>`_
1.3 to 1.7.1                            `.NET Core 3.1.x <https://dotnet.microsoft.com/en-us/download/dotnet/3.1>`_
1.2.0 to 1.2.2                          `.NET Core 2.1.x <https://dotnet.microsoft.com/en-us/download/dotnet/2.1>`_
1.0.0 to 1.1.1                          `.NET Core 2.0.x <https://dotnet.microsoft.com/en-us/download/dotnet/2.0>`_
======================================  =================================================================================

- You can see the version number of the latest SCM Backup release `here <https://github.com/christianspecht/scm-backup/releases/latest>`_
- Pick any patch version of the appropriate .NET version from the download page
- Install the **runtime** *(not the SDK)*
- SCM Backup is a console app, so the .NET Runtime is sufficient

  *(the ASP.NET Core Runtime or .NET Desktop Runtime will also work, but contain more than SCM Backup needs)*


.. note::

    So far, SCM Backup has been written on Windows only. Technically, it should run on Linux and MacOS as well.
    
    CI (including tests) is also `running on Linux <https://github.com/christianspecht/scm-backup/actions/workflows/ci-linux.yml>`_, and we *know* that there are users on Linux and MacOS.


Source control software
+++++++++++++++++++++++

SCM Backup doesn't come with its own versions of `Git <https://git-scm.com/>`_ and/or `Mercurial <https://www.mercurial-scm.org/>`_, so the respective SCM needs to be installed on your machine if you have at least one repository of the given type.

By default, SCM Backup expects all source control software to be in your path, so it just needs to execute ``git``, ``hg`` etc. without a complete path, although it's possible to :ref:`specify the path to the executable in the config <config-scms>`.

Note that at runtime, SCM Backup checks the presence of all required SCMs on your system. It will stop if you have repositories needing a SCM which is not present on your system.


Download
--------

At the moment, there are only .zip downloads.

Download the .zip file from `the latest release <https://github.com/christianspecht/scm-backup/releases/latest>`_ and unzip it into a folder of your choice.


How to run
----------

.. warning::

    You should edit the configuration file before running SCM Backup for the first time!
    
    :doc:`Read the guide </config>` for more information.

Run the actual application by executing ``ScmBackup.exe`` 



Windows Task Scheduler
++++++++++++++++++++++

To run SCM Backup via Windows Task Scheduler, you need to specify the path to the exe **and** the directory (in "Start in") in the "Edit Action" screen:

.. image:: install-scheduler.png

Omitting the directory `can cause problems <https://github.com/christianspecht/scm-backup/issues/30>`_.


Docker
++++++

The `Dockerfile contributed by lessismore-sparkvision <https://github.com/christianspecht/scm-backup/blob/master/src/ScmBackup/Dockerfile>`_ is included in the source tree from version 1.8.0 onwards.
It builds a Linux image with Git installed. The following commands use Bash and a local Docker engine.

Build the image from the root of a clean `SCM Backup source checkout <https://github.com/christianspecht/scm-backup>`_ (the directory containing ``src``).
Keep your personal settings outside the checkout because the build copies files from it.

.. code-block:: bash

    docker build -f src/ScmBackup/Dockerfile -t scmbackup:local .

For the first run, create a directory for your backups and copy the sample settings to a new file on the host.

.. code-block:: bash

    mkdir -p "$HOME/scm-backup-data/backups"
    cp -i src/ScmBackup/settings.yml "$HOME/scm-backup-data/settings.yml"

Edit ``$HOME/scm-backup-data/settings.yml``. Configure your :ref:`sources <config-sources>` and replace the existing :ref:`localFolder <config-folder>` value with the path **inside the container**.

.. code-block:: yaml

    localFolder: /app/backups

The container user needs read access to the settings file and write access to the backups directory.
On Linux, if you own both, you can add ``--user "$(id -u):$(id -g)"`` immediately after ``--rm`` below to run with your user and group IDs.

Run the backup with two `bind mounts <https://docs.docker.com/engine/storage/bind-mounts/>`_.

.. code-block:: bash

    docker run --rm \
        --mount "type=bind,src=$HOME/scm-backup-data/settings.yml,dst=/app/settings.yml,readonly" \
        --mount "type=bind,src=$HOME/scm-backup-data/backups,dst=/app/backups" \
        scmbackup:local

Docker removes the container when it exits. The files stay in ``$HOME/scm-backup-data/backups`` on the host.
Keep this directory private because SCM Backup also copies your settings to ``_config`` there.

The following community resources are also available. The SCM Backup maintainer cannot provide Docker support.

- `PowerShell scripts and instructions for using the bundled Dockerfile on Linux <https://github.com/pbklink/scm-backup-linux-docker-scripts>`__
- `Dockerfile by norbdev <https://github.com/christianspecht/scm-backup/issues/51>`_
- `Dockerfile by juris <https://github.com/christianspecht/scm-backup/issues/49#issuecomment-830032953>`_
- `Pre-made Docker image by Juro <https://hub.docker.com/r/juroapp/scm-backup>`_ [#prebuilt]_





.. rubric:: Footnotes

.. [#prebuilt] This is a pre-built container, but the build script that was used to make this image is not published. Before using it, you should validate that it contains nothing unexpected *(or if you're not sure, use one of the Dockerfiles instead)*. For more information, read `this <https://github.com/christianspecht/scm-backup/issues/67>`_.

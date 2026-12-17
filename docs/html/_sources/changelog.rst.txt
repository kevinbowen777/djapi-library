.. _`changelog`:

=========
Changelog
=========

``djapi-library`` issues are filed on `GitHub <https://github.com/kevinbowen777/djapi-library/issues>`_, and each ticket number here corresponds to a closed GitHub issue.

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_, and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

This project uses `towncrier <https://towncrier.readthedocs.io/>`_ for keeping
the changelog. DO NOT commit any changes to this file.

Backward incompatible (breaking) changes should only be introduced in major versions
with advance notice in the **Deprecations** section of releases.


..
    You should *NOT* be adding new change log entries to this file, this
    file is managed by towncrier. You *may* edit previous change logs to
    fix problems like typo corrections or such.
    To add a new change log entry, please see
    https://pip.pypa.io/en/latest/development/contributing/#news-entries
    but note that in toolbox the "news/" directory is named "changelog/".

.. towncrier release notes start

djapi-library 0.3.10 (2026-12-17)
=================================

New features
------------

-  (`#602 <https://github.com/kevinbowen777/djapi-library/issues/602>`_): Add support for Python 3.15

-  (`#602 <https://github.com/kevinbowen777/djapi-library/issues/602>`_): Upgrade Django to 6.1.4


Security updated
----------------

-  (`#600 <https://github.com/kevinbowen777/djapi-library/issues/600>`_): Rewrite GitHub actions with zizmor remediation


Contributor-facing changes
--------------------------

-  (`#599 <https://github.com/kevinbowen777/djapi-library/issues/599>`_): Upgrade BitBucket remote repo URL

djapi-library 0.3.9 (2026-11-05)
================================

Security updated
----------------

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update pip to 26.2.2

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update certifi to 2026.10.23

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update django-allauth to 65.21.1

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update .python-version with 3.14.10, 3.13.18, 3.12.16

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update pillow to 13.0.0

-  (`#597 <https://github.com/kevinbowen777/djapi-library/issues/597>`_): Update Django to 6.1.3

-  (`#597 <https://github.com/kevinbowen777/djapi-library/issues/597>`_): Update psycopg to 3.3.8


Improved documentation
----------------------

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Remove legacy license classifier


Contributor-facing changes
--------------------------

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update djlint to 1.49.9

-  (`#596 <https://github.com/kevinbowen777/djapi-library/issues/596>`_): Update nox to 2026.10.20

djapi-library 0.3.8 (2026-10-18)
================================

Security updated
----------------

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update pillow to 13.0.0

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update django-allauth to 65.20.0

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update djangorestframework

-  (`#594 <https://github.com/kevinbowen777/djapi-library/issues/594>`_): Update Django to 6.1.2


Contributor-facing changes
--------------------------

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update djlint to 1.46.4

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update testing for Python 3.14.8, 3.13.16, 3.12.15

-  (`#589 <https://github.com/kevinbowen777/djapi-library/issues/589>`_): Update ruff rules & fix reported errors

djapi-library 0.3.7 (2026-10-04)
================================

Improved documentation
----------------------

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Restructure documentation

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Link CHANGELOG to Sphinx documentation

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Add myst-parser dependency

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Add CONTRIBUTING document


Security updated
----------------

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update django-allauth to 65.19.7


Contributor-facing changes
--------------------------

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update psycopg to 3.3.6

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update djlint to 1.46.2

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update factory-boy to 3.3.3

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update werkzeug to 3.1.9

-  (`#538 <https://github.com/kevinbowen777/djapi-library/issues/538>`_): Update django-countries to 9.1.0

-  (`#590 <https://github.com/kevinbowen777/djapi-library/issues/590>`_): Fix FactoryBoy DeprecationWarning messages

-  (`#591 <https://github.com/kevinbowen777/djapi-library/issues/591>`_): Fix Coverage context warnings

-  (`#592 <https://github.com/kevinbowen777/djapi-library/issues/592>`_): Fix UnorderedObjectListWarning

djapi-library 0.3.6 (2026-09-13)
================================

Contributor-facing changes
--------------------------

-  (`#576 <https://github.com/kevinbowen777/djapi-library/issues/576>`_): Initial zizmor remediation. Pin GitHub actions to hashes.

-  (`#579 <https://github.com/kevinbowen777/djapi-library/issues/579>`_): Update nox to 2026.8.17

-  (`#579 <https://github.com/kevinbowen777/djapi-library/issues/579>`_): Update gunicorn to 26.1.0

-  (`#579 <https://github.com/kevinbowen777/djapi-library/issues/579>`_): Update testing to Python 3.14.7, 3.13.15, and 3.12.14

-  (`#579 <https://github.com/kevinbowen777/djapi-library/issues/579>`_): Update django-debug-toolbar to 7.1.1

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update djlint to 1.46.1

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update towncrier to 26.9.0

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update django-countries to 9.1.0

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update psycopg to 3.3.5

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update django-allauth to 65.19.2

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Update django-debug-toolbar to 8.0.0

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Upgrade environs to 15.2.0

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Upgrade gunicorn to 26.2.0

-  (`#585 <https://github.com/kevinbowen777/djapi-library/issues/585>`_): Replace master with main in static gh action

-  (`#586 <https://github.com/kevinbowen777/djapi-library/issues/586>`_): Upgrade GitHub actions to latest versions


New features
------------

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Upgrade Django to 6.1.1

-  (`#584 <https://github.com/kevinbowen777/djapi-library/issues/584>`_): Upgrade djangorestframework to 3.18.1

djapi-library 0.3.5 (2026-08-03)
================================

Improved documentation
----------------------

-  (`#553 <https://github.com/kevinbowen777/djapi-library/issues/553>`_): Add towncrier 25.8.0.


New features
------------

-  (`#578 <https://github.com/kevinbowen777/djapi-library/issues/578>`_): Upgrade to Django 6.0.8

djapi-library 0.3.4 (2026-07-31)
================================

Contributor-facing changes
--------------------------

- : Add Python 3.14 support.

-  (`#574 <https://github.com/kevinbowen777/djapi-library/issues/574>`_): Rename default branch to main.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#568 <https://github.com/kevinbowen777/djapi-library/issues/568>`_): Drop support for Python 3.11.


New features
------------

-  (`#537 <https://github.com/kevinbowen777/djapi-library/issues/537>`_): Upgrade Django to 6.0.7.

djapi-library 0.3.3 (2025-05-08)
================================

Contributor-facing changes
--------------------------

-  (`#483 <https://github.com/kevinbowen777/djapi-library/issues/483>`_): Update Poetry to 2.1.2.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#478 <https://github.com/kevinbowen777/djapi-library/issues/478>`_): Drop Python 3.10 support.


Improved documentation
----------------------

-  (`#477 <https://github.com/kevinbowen777/djapi-library/issues/477>`_): Update Sphinx to 8.2.3.


New features
------------

-  (`#422 <https://github.com/kevinbowen777/djapi-library/issues/422>`_): Upgrade Docker image to Python 3.13

-  (`#482 <https://github.com/kevinbowen777/djapi-library/issues/482>`_): Upgrade Django Rest Framework to 3.16.0.

-  (`#484 <https://github.com/kevinbowen777/djapi-library/issues/484>`_): Upgrade Django to 5.2.


Security updated
----------------

-  (`#487 <https://github.com/kevinbowen777/djapi-library/issues/487>`_): Replace safety package with pip-audit.

djapi-library 0.3.2 (2025-01-24)
================================

Contributor-facing changes
--------------------------

-  (`#416 <https://github.com/kevinbowen777/djapi-library/issues/416>`_): Add support for Python 3.13

-  (`#460 <https://github.com/kevinbowen777/djapi-library/issues/460>`_): Re-build pyproject for Poetry 2.0.


New features
------------

-  (`#451 <https://github.com/kevinbowen777/djapi-library/issues/451>`_): Upgrade Django to 5.1.4

djapi-library 0.3.0 (2023-12-25)
================================

Contributor-facing changes
--------------------------

-  (`#169 <https://github.com/kevinbowen777/djapi-library/issues/169>`_): Migrate to non-root Docker user & venv.

-  (`#173 <https://github.com/kevinbowen777/djapi-library/issues/173>`_): Update Python to 3.12.0.

-  (`#323 <https://github.com/kevinbowen777/djapi-library/issues/323>`_): Upgrade Poetry to 1.7.1.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#320 <https://github.com/kevinbowen777/djapi-library/issues/320>`_): Drop support for Python 3.9.


Improved documentation
----------------------

- : Update Sphinx theme to Furo


New features
------------

-  (`#331 <https://github.com/kevinbowen777/djapi-library/issues/331>`_): Upgrade to Django 5.0.

djapi-library 0.2.0 (2023-05-16)
================================

Contributor-facing changes
--------------------------

-  (`#206 <https://github.com/kevinbowen777/djapi-library/issues/206>`_): Install ruff. Drop flake8-* packages.

djapi-library 0.1.0 (2023-05-08)
================================

Contributor-facing changes
--------------------------

- : Add django-debug-toolbar.

- : Implement Swagger-UI API View

- : Migrate from pipenv to Poetry

- : Mirror to GitLab.

-  (`#166 <https://github.com/kevinbowen777/djapi-library/issues/166>`_): Migrate from SQLite to PostgreSQL

-  (`#178 <https://github.com/kevinbowen777/djapi-library/issues/178>`_): Add support for Python 3.12.

-  (`#185 <https://github.com/kevinbowen777/djapi-library/issues/185>`_): Re-write for compatibility with Poetry 1.4.1.

-  (`#189 <https://github.com/kevinbowen777/djapi-library/issues/189>`_): Upgrade PostgreSQL to 15.2

-  (`#207 <https://github.com/kevinbowen777/djapi-library/issues/207>`_): Upgrade Django to 4.2.1

-  (`#3 <https://github.com/kevinbowen777/djapi-library/issues/3>`_): Implement nox for testing


Improved documentation
----------------------

- : Add Sphinx for documentation

djapi-library 0.0.1 (2022-07-19)
================================

Contributor-facing changes
--------------------------

- : Add support for Python 3.10


New features
------------

- : Build Docker support for Heroku deployment.

- : Support Django 4.0.6


Miscellaneous internal changes
------------------------------

- : Initial commit

Setup and account guide
=======================

News App is a Django newsroom with reader, journalist and editor accounts.
The ordinary account journeys use the website; no administrator account is
required. It also provides a token-authenticated REST API.

Get the project
---------------

Install Git, then run these commands in PowerShell:

.. code-block:: powershell

   git clone https://github.com/KnightMphande/news-app-consolidation.git
   cd news-app-consolidation

Choose either the local Python setup or Docker Compose. They use separate
databases. Each new database starts without users or published articles.

Local Python setup
------------------

Install Python 3.14 and MariaDB, and start the MariaDB service. From the
directory containing ``manage.py``, run:

.. code-block:: powershell

   py -3.14 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   Copy-Item .env.example .env
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   notepad .env

Set ``NEWS_SECRET_KEY`` to the generated value. Set ``NEWS_DB_PASSWORD`` to
the password you choose for the application database user. Keep this file
private; ``.gitignore`` excludes it. Values containing ``#`` must be quoted.

In a MariaDB administrator session, create the database and the application
account. Replace ``CHOOSE_A_PASSWORD`` with the same password used in ``.env``:

.. code-block:: sql

   CREATE DATABASE news_app CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'news_app_user'@'localhost' IDENTIFIED BY 'CHOOSE_A_PASSWORD';
   GRANT ALL PRIVILEGES ON news_app.* TO 'news_app_user'@'localhost';
   GRANT ALL PRIVILEGES ON test_news_app.* TO 'news_app_user'@'localhost';

The separate ``test_news_app`` database is created and removed by the test
runner. Do not use it to store application data.

Back in PowerShell:

.. code-block:: powershell

   python manage.py migrate
   python manage.py setup_roles
   python manage.py check
   python manage.py test news
   python manage.py runserver

Open ``http://127.0.0.1:8000/``. Stop the server with ``Ctrl+C`` when finished.

Docker Compose setup
--------------------

Start Docker Desktop with Linux containers. No host Python environment or
host MariaDB installation is required for this option. In the cloned project:

.. code-block:: powershell

   Copy-Item .env.example .env
   notepad .env

Choose private values for ``NEWS_SECRET_KEY``, ``NEWS_DB_PASSWORD`` and
``NEWS_DB_ROOT_PASSWORD``. Use different application and root passwords.
Then run:

.. code-block:: powershell

   docker compose config --quiet
   docker compose up --build -d
   docker compose ps
   docker compose logs --tail 60 web

Compose waits for the database, applies migrations and configures role groups.
Open ``http://127.0.0.1:8000/``. Approval notification emails appear in the
server logs; external SMTP credentials are not required.

.. code-block:: powershell

   docker compose exec web python manage.py check
   docker compose down

Stopping the containers preserves the named database volume. Adding ``-v``
to the shutdown command erases that database. Changing ``.env`` passwords
does not reset passwords in an existing database volume.

Account journeys
----------------

Select **Create account** from the login page and choose one of three roles.
The account is signed in automatically and receives its matching role group.

Journalist
~~~~~~~~~~

Use **Create article** to write a story. Leave the publisher blank to publish
independently, or select a publication whose newsroom includes your account.
The story is a draft until an editor approves it. Journalists can edit or
delete their own stories and curate newsletters from approved articles.

Editor
~~~~~~

Use **Publishers** to create a publication, then select its editors and
journalists. The creating editor retains management access. Use the article
list to open a draft and select **Approve and publish**. Editors can also
create newsletters from approved articles and manage existing content.

Reader
~~~~~~

Read published articles and newsletters. Use **My subscriptions** to follow
publishers and journalists. Saving an empty selection removes subscriptions.
Draft articles are hidden from readers, including inside existing newsletters.

Article approval
~~~~~~~~~~~~~~~~

An edit that changes an article returns it to review. An unchanged browser
form preserves its approval. Repeating approval without a new edit does not
send notifications again. A delivery failure is reported to the editor without
undoing publication.

API access
----------

POST JSON credentials to ``/api/token/`` and include the returned token in
the ``Authorization: Token YOUR_TOKEN`` header on later requests.

.. list-table:: Article API
   :header-rows: 1
   :widths: 42 18 40

   * - Route
     - Methods
     - Purpose
   * - ``/api/articles/``
     - GET, POST
     - Published articles; journalist submissions
   * - ``/api/articles/subscribed/``
     - GET
     - Reader subscription feed
   * - ``/api/articles/<id>/``
     - GET, PUT, DELETE
     - Published detail; authorised content management
   * - ``/api/articles/<id>/approve/``
     - POST
     - Editor approval

The separate ``/api/approved/`` endpoint accepts short-lived signed events
from this application. It does not accept ordinary unsigned approval requests.

Build the documentation
-----------------------

From the project root in an activated Python environment:

.. code-block:: powershell

   python -m pip install -r requirements-docs.txt
   python -m sphinx -E -a -b html -W --keep-going docs docs/_build/html
   Start-Process .\docs\_build\html\index.html

Documentation imports use a temporary in-memory SQLite database and do not
read the application database. Generated HTML is committed for this assessment.

Git workflow
------------

The ``docs`` branch contains separate commits for the documented scripts and
the Sphinx source and output. The ``container`` branch contains the Docker
and Compose configuration. Both branches are merged into ``main``.
The repository also includes ``ASSESSMENT.md`` and ``VALIDATION.md`` so the
project structure, development workflow and recorded platform checks are
easy to find.

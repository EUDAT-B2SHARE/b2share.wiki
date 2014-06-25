# git repository structure

During the transition to the new version of the invenio/next branch, there will be two important git branches in our repository: 

 - `master`: contains the overlays for the old invenio/next and deployment scripts for the overlays. The folders in this branch are `invenio` (changes of original invenio files), `simplestore` (new files needed by b2share) and `deployment` (scripts for adding the overlays)
 - `b2share-next`: contains a full copy of the invenio/next branch, modified as needed by b2share. It is no longer an overlay but a full modification of invenio (hopefully our code will be in new modules and extensions)

The transition plan is to migrate the overlay code from `master` to `b2share-next` and then replace master with b2share-next completely.

The diff between our b2share-next branch and the invenio code can now be inspected with:

````
$ git diff b2share-next invenio/next
````

where `invenio` is supposed to be a git remote. This git remote can be set up with the command:

````
$ git remote add invenio https://github.com/inveniosoftware/invenio.git
````


# Tools & Services

- the installation uses the python environments (virtualenv); grunt tasks don't work properly without it
- **bower** is a package management used for automatically downloading front-end packages. The installation script uses it to download locally (to the `bower_components` folder) all the packages specified in `bower.json`. The important ones are `bootstrap`, `bootstrap-switch`, `less`, `jquery`, `plupload`, `typeahead`.
- **grunt** is a javascript task runner. It is used during the installation to copy the front-end files downloaded by bower to the final installation path, then to minify some javascript files (see `Gruntfile.js` and the `grunt` folder).
- **celery** is a (distributed) task queue. Not sure exactly what it is used for. We can use **flower** to monitor the celery tasks: [flower-docs](http://celery.readthedocs.org/en/latest/userguide/monitoring.html#flower-real-time-celery-web-monitor)
- **mysql** is used for the database, via SQL-Alchemy
- **redis** is used as cache for search results

# Problems

- `BundleError: something/something.css does not exist`
    + Solution: rerun `$ inveniomanage collect`

# Development workflow

For development, start b2share with:

````
$ inveniomanage runserver -d -r
````

This will enable the debug mode (the werkzeug debugger) and automatic monitoring of the python files for changes.

- python sources: the installation creates a python egg link (an 'editable' package) for the sources, which can be edited directly. 
- the templates are located in several extensions/modules, in `templates` folders. They can also be edited directly and are reloaded automatically when using the `inveniomanage runserver -r`
- most of the img, js, css files are located in `invenio/base/static`; all the statics are copied to the `.virtualenv/var/invenio.base-instance/` folder by the `$ inveniomanage collect` command (uses flask-collect). 

**After editing css or js files, run `inveniomanage collect` for the changes to take effect**.

# Code paths

- running `inveniomanage xxx` seems to map to the python code in `base/scripts/xxx.py`, via `flask.script` (see [http://flask-script.readthedocs.org/](http://flask-script.readthedocs.org/))
- `inveniomanage runserver` starts the server in debug mode, also via flask script extension [http://flask-script.readthedocs.org/#runserver](http://flask-script.readthedocs.org/#runserver). The root function that creates and initialises the app object is `base/factory.py/create_app`; presumably when running on apache, the `base/factory.py/create_wsgi_app` function must be called.

- the packages/blueprints/modules/extensions are automatically discovered through the use of the flask registry extension (written by the Invenio people themselves) [http://flask-registry.readthedocs.org/](http://flask-registry.readthedocs.org/). 

# Transition of files

Below is a list of files belonging to the old "next" branch of invenio that have been modified for our purposes in b2share. For each one of these files we must find the modified code (diff) and port it to the new "b2share-pu" branch, if the change is still needed. It is preferable that the code changes be not ported at all, if they can be replaced by configuration options or by developing additional extensions.

	lib/bibdocfile.py
		- unported
	lib/bibformat_elements/bfe_abstract.py
		- unported
	lib/bibformat_elements/bfe_authors.py
		- unported
	lib/bibformat_elements/bfe_fulltext.py
		- unported
	lib/bibformat_elements/bfe_fulltext_mini.py
		- unported
	lib/bibformat_elements/bfe_keywords.py
		- unported
	lib/bibformat_elements/bfe_metadata.py
		- unported
	lib/bibupload.py
		- unported
	lib/inveniogc.py
		- unported
	lib/oai_repository_server.py
		- unported
	lib/record_blueprint.py
		- unported
	lib/webaccount_blueprint.py
		- unported
	lib/webaccount_forms.py
		- unported
	lib/webcomment_templates.py
		- unported
	lib/websearch_blueprint.py
		- unported
	lib/websearch_facet_builders.py
		- unported
	lib/websearch_model.py
		- unported
	lib/websearch_templates.py
		- unported
	lib/websearch_webinterface.py
		- unported
	lib/websession_templates.py
		- unported
	lib/webtag_user_settings.py
		- unported
	lib/webuser.py
		- unported
	etc/bibformat/format_templates/Default_HTML_actions.bft
		- unported
	etc/bibformat/format_templates/metadata.bft
		- unported
	etc/bibformat/output_formats/HDMD.bfo
		- unported
	templates/breadcrumbs.html
		- unported
	templates/footer.html
		- unported
	templates/format_templates
		- unported
	templates/format_templates/Default_HTML_brief.tpl
		- unported
	templates/header.html
		- unported
	templates/mail_html.tpl
		- unported
	templates/mail_text.tpl
		- unported
	templates/page.html
		- unported
	templates/record.html
		- unported
	templates/webaccount_index.html
		- unported
	templates/webaccount_login.html
		- unported
	templates/websearch_helpers.html
		- unported
	templates/websearch_index.html
		- unported
	templates/websearch_results.html
		- unported
	templates/websearch_search.html
		- unported
	templates/websession_account_address_activation_email_body.html
		- unported
	var/www/css/websearch_index.css
		- unported
Copy dubdubdub/local_settings.py.sample to dubdubdub/local_settings.py
Edit auth details as appropriate.

Create virtualenv.
pip install -r requirements/local.txt

python manage.py syncdb
python manage.py collectstatic

Setup vhost file pointing to dudbdubdub/wsgi.py
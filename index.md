<!-- kiwifruit documentation master file, created by
sphinx-quickstart on Tue Feb 10 14:11:13 2026.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive. -->

# kiwifruit-server documentation

Backend REST API for the kiwifruit social reading app, built with Flask and SQLite.

# Contents:

* [Overview](overview.md)
  * [Base URL](overview.md#base-url)
  * [Authentication](overview.md#authentication)
  * [Data Models](overview.md#data-models)
  * [Quick-start](overview.md#quick-start)
* [API Reference](api.md)
  * [`close_connection()`](api.md#app.close_connection)
  * [`comments_handler()`](api.md#app.comments_handler)
  * [`create_session()`](api.md#app.create_session)
  * [`create_user()`](api.md#app.create_user)
  * [`follow_user()`](api.md#app.follow_user)
  * [`get_db()`](api.md#app.get_db)
  * [`get_followers()`](api.md#app.get_followers)
  * [`get_following()`](api.md#app.get_following)
  * [`get_user()`](api.md#app.get_user)
  * [`get_username_from_token()`](api.md#app.get_username_from_token)
  * [`handle_exception()`](api.md#app.handle_exception)
  * [`handle_http_exception()`](api.md#app.handle_http_exception)
  * [`init_db()`](api.md#app.init_db)
  * [`post_comments()`](api.md#app.post_comments)
  * [`post_detail()`](api.md#app.post_detail)
  * [`post_like()`](api.md#app.post_like)
  * [`posts_handler()`](api.md#app.posts_handler)
  * [`update_user()`](api.md#app.update_user)
  * [`uploaded_file()`](api.md#app.uploaded_file)

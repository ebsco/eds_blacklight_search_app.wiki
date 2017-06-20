# Overview

There are 2 EDS session properties that need to be represented in Blacklight:

| Key        | Description      | Where |
| ------------- |-------------|--------------------------|
| guest      | This is a user session-specific property that flags whether the user is an EDS guest or not. It's either true or false. | catalog_controller.rb |
| eds_session_token      | This is user session-specific.      |  catalog_controller.rb |

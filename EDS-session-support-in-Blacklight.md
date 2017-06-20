# Overview

There are 3 EDS session properties that need to be represented in Blacklight:


1. **Guest**: a session-specific property that flags whether the user is an EDS guest or not. It is either true or false.
   
   Catalog_controller updates session[‘guest’] whenever current_or_guest_user.guest changes.
  
2. **Auth Token**: this is global (is shared among Blacklight users) and should be cached and refreshed every 30 minutes. 


3. **Session Token**: this is session-specific.

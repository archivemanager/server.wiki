The Data Dictionary provides a dynamic schema definition language for the highly flexible entity-association data model that drives AM.  Using the built-in editor in AM you can create custom object models (or edit the default ones) by defining the properties of your objects as you see them.  Manage validation constraints and pick list values then define the associations between objects.  The data dictionary automatically drives validation, with EntityListener's we can implement more complex constraints.

By default AM runs with several dictionaries that provide fundamental services these dictionaries include -
1. System - User, Group, Role
2. Dictionary - Dictionary, Model, Field
3. Repository - Repository, Collection, Item
4. Classification - Notable Figures and Subjects
5. Content - Files and WebLinks
6. Archive - Item extensions for the Archival model

A dictionary contains Models for all of the objects in your domain, it provides the properties and settings for automatically defining business rules.  Each Model contains property definitions that dictate the type, size and display rules for each field in the database.  Models also define the associations with other Models, associations can also include properties.  

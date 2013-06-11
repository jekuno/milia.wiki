### milia 0.3.38 10-June-2013
* updated to Rails 3.2.13
* updated shoulda
* fixed InvalidTenantException checking logic, added a test, and corrected the ::Milia::Control:: reference.
* corrected lib/milia/base.rb callback logic, eliminating unnecessary before_update and incorporating the validity check in before_save.
* updated and checked that tests run under current version.
* corrected devise_for :users change in config/routes.rb to be in line with devise 2.1.2.
* update test/railsapp bundle and removed incorrect test_helper require for shoulda


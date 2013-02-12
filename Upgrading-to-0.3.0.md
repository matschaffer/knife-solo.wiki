## Solo.rb change to avoid using file_cache_path

This change will require altering existing "kitchens" or other repos that you're using with knife-solo.

In previous versions `solo.rb` was generated as part of the `solo init` or `kitchen` commands. This version of `solo.rb` also overloaded the definition of `file_cache_path` which caused a number of issues (#1, #86, #125, #128, #177)

### Upgrade Option 1: Standard solo.rb

If your `solo.rb` file looks like the following, delete it

```rb
file_cache_path           "/tmp/chef-solo"
data_bag_path             "/tmp/chef-solo/data_bags"
encrypted_data_bag_secret "/tmp/chef-solo/data_bag_key"
cookbook_path             [ "/tmp/chef-solo/site-cookbooks",
                            "/tmp/chef-solo/cookbooks" ]
role_path                 "/tmp/chef-solo/roles"
```

When no `solo.rb` is present `knife cook` will transfer your kitchen to `$HOME/chef-solo` and dynamically generate an approproate `solo.rb` on the server at run time.

### Upgrade Option 2: Custom solo.rb

If you need a custom `solo.rb` you'll need to also add this line to either your `solo.rb` or your knife config (e.g. `./.chef/knife.rb`, `~/.chef/knife.rb`).

```rb
knife[:solo_path] = '/tmp/chef-solo'
```

If knife-solo sees this configuration it will transfer your kitchen to that path on the server.

Note that this configuration is resolved on your workstation so using `ENV['HOME']` or other variables will resolve to your workstation's path (i.e., `/Users/mat` on OS X) so using canonical paths for everything is advisable. This is especially true for the `cookbook_path` which knife-solo will use to determine where to put patch cookbooks.

If you have any questions on this change please [file an issue](/matschaffer/knife-solo/issues) and we'll do our best to find a solution for you.

Thanks!
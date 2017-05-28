I setup a site on called `jpry` and now I use the following script to run this provision code manually.

```
#!/bin/bash

php provision/init.php \
--vvv_path_to_site="/vagrant-local/www/jpry" \
--vvv_config="/vagrant/vvv-custom.yml" \
--site="jpry" \
--site_escaped="jpry" \
--vm_dir="/vagrant/www/jpry"
```

I've found this helpful in testing changes, without waiting for the vagrant provision code for the site to run.
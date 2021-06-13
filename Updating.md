### Enable Maintenance Mode
```bash
cd /var/www/dashboard
php artisan down
```
### Pulling the new files
```bash
sudo git pull
chmod -R 755 /var/www/dashboard
```

### Update dependencies
```bash
composer install --no-dev --optimize-autoloader
```

### Updating the database
```bash
php artisan migrate --seed --force
```

### Clear Compiled Template Cache
```bash
php artisan view:clear
php artisan config:clear
```

### Set permissions
```bash
# If using NGINX or Apache (not on CentOS):
chown -R www-data:www-data /var/www/dashboard/*

# If using NGINX on CentOS:
chown -R nginx:nginx /var/www/dashboard/*

# If using Apache on CentOS
chown -R apache:apache /var/www/dashboard/*
```

### Disable Maintenance Mode
```bash
php artisan up
```

## Disclaimer
Warning, The dashboard is currently in pre-release and may contain some bugs 🐛 <br/>
Use This dashboard at your own risk.

If you notice any bugs or would like something to be improved or added, let us know by making a [GitHub Issue](https://github.com/ControlPanel-gg/dashboard/issues/new/choose)<br /> for any major security risk contact _AVMG#1234_


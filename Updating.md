### Enable Maintenance Mode
```bash
cd /var/www/dashboard
php artisan down
```
### Pulling the new files
```bash
sudo git pull
```

### Updating the database
```bash
php artisan migrate --seed --force
```

### Cache Config Files and Views
```bash
php artisan config:cache
php artisan view:cache
```

### Disable Maintenance Mode
```bash
php artisan up
```

## Disclaimer
Warning, The dashboard is currently in pre-release and may contain some bugs 🐛 <br/>
Use This dashboard at your own risk.

If you notice any bugs or would like something to be improved or added, let us know by making a [GitHub Issue](https://github.com/ControlPanel-gg/dashboard/issues/new/choose)<br /> for any major security risk contact _AVMG#1234_


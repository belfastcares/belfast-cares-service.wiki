
### Postgres fails to start (after working previously)
If postgresql fails to start, you may need to stop postgres and remove your postmaster.pid 

```
brew services stop postgresql
ps axu | grep postgresql
cd /usr/local/var/postgres
rm postmaster.pid
brew services start postgresql
```
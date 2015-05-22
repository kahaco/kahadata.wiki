### uwsgi
- To run app under uwsgi:
```bash
nishan@ImaginedBox ~ $ uwsgi --socket 127.0.0.1:9090 --wsgi-file uwsgi.py --chdir /home/kaha/kahadata/ --callable app --process 4 --threads 2 --stats /tmp/stats.socket --daemonize /var/log/uwsgi.log -H /home/kaha/kahadata/pyenv
```
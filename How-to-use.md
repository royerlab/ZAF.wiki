How to use
==========

## Command Line Interface(CLI)

ZAF software provides a small command line interface(CLI). With the help of CLI one can run the ZAF with
```bash
python -m python.zaf.cli run
```

Other commands are not implemented yet. There two other(`last5`, `last50`) dummy commands not doing anything particular at the moment.

## Scheduling Feeding

It is very useful to be able to schedule feeding sessions. ZAF software has no builtin feature to have scheduled feeding sessions but this can be achieved by using [crontab](https://man7.org/linux/man-pages/man5/crontab.5.html) on Raspbian OS.

To create new crontab tasks or edit existing tasks one can do:
```bash
crontab -e
```

To list the existing crontab tasks you can do:
```bash
crontab -l
```

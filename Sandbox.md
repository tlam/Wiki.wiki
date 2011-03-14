1. Check a unicode name
```
    import unicodedata
    unicodedata.name(u'\u00c3')
    unicodedata.name(u'\u00a9')
```
1. Check substring in string
```py
if 'Hi' in 'Hi There':
    print 'Success!'
```
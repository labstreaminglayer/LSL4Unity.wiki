Propaply your using a dynamic language like matlab, python or julia to analyze your the data create by an experiment using LSL. Each dynamic language proposes features to dynamicaly create structures contain information. You can make use of them if you define your markers in a way that they can get easily parsed to such a structure.

For instance, matlab supports so called dynamic expressions.
```matlab
>> t.('bla') = 'blub'
```
Which results in:

> t = 

> bla: 'blub'

a struct with the field _bla_ containing the value _blub_.

With this knowledge in mind. We could imaging the following pattern for a marker.

> _MarkerProperty_(_PropertyValue_)

Which could easily be parsed through a regular expression:
> ((\w+)\((\w+)\))

```matlab
>> [ match tokens ] = regexp(ts,tp,'match', 'tokens')
```
which results in:

    match = 

    'bla(blub) '    'fizz(buzz) '    'foo(bar)'


    tokens = 

    {1x2 cell}    {1x2 cell}    {1x2 cell}

The interesting things are the tokens! These could be used to define our struct through using them as name - value pairs defining the structs fields!

```matlab
>> x.(tokens{1}{1}) = tokens{1}{2}

x =

    bla: 'blub'
```

# Python 

```python
ts = "bla(blub) fizz(buzz) foo(bar)"
tp = "\s*(?P<prop>(?P<name>\w+)\((?P<val>\w+)\))+\s*
m = re.findall(tp, ts) 
```
> m = [('bla(blub)', 'bla', 'blub'), ('fizz(buzz)', 'fizz', 'buzz'), ('foo(bar)', 'foo', 'bar')]
Welcome to the FakeFLAC wiki!

bugs:

```
/home/yacin/Miss E... So Addictive/30 - Higher Ground.flac    100
/usr/lib/python2.7/dist-packages/numpy/lib/scimath.py:310: RuntimeWarning: divide by zero encountered in log10
  return nx.log10(x)
fakeflac.py:28: RuntimeWarning: invalid value encountered in double_scalars
  if a[-i-dx]-a[-i]>diff:
/home/yacin/Miss E... So Addictive/20 - Silent track.flac     100
/usr/lib/python2.7/dist-packages/numpy/lib/scimath.py:310: RuntimeWarning: divide by zero encountered in log10
  return nx.log10(x)
fakeflac.py:28: RuntimeWarning: invalid value encountered in double_scalars
  if a[-i-dx]-a[-i]>diff:
/home/yacin/Miss E... So Addictive/19 - Silent track.flac     100
```

```
/home/yacin/Portishead - Dummy - 1994 - LP/08. Pedestal.flac
Traceback (most recent call last):
  File "fakeflac.py", line 41, in <module>
    input_data = read(sys.argv[1])
  File "/usr/local/lib/python2.7/dist-packages/scipy/io/wavfile.py", line 251, in read
    "has {}-bit data.".format(bit_depth))
ValueError: Unsupported bit depth: the wav file has 24-bit data.
```
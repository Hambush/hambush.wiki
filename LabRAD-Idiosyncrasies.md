Here is a list of some common LabRAD idiosyncracsies that might catch a user off-guard.

#### Floats in the Registry
When a float is specified a number preceding and following the decimal must be specified.

Valid:
```python
1.0
```

Invalid:
```python
1
```

Valid:
```python
0.02
```

Invalid:
```python
.02
```

The Registry editor will indicate here that there is a problem by italicising the text and highlighting it in red.
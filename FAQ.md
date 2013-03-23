# Frequently Asked Questions

### How are msisdn numbers represented?

You generally need to use the '+' sign to define an international number. Numbers without the initial '+' are supposed to be national - something that may or may not work.

So

```
MsIsdn recipient = new MsIsdn("306974000000");
```

is defined as a national number, but most of the times it works. For more fine grained control, or if you face issued with  your provider, you can use the detailed syntax like this:


```
MsIsdn recipient = new MsIsdn("306974000000", Type.International);
```

or

```
MsIsdn recipient = new MsIsdn("6974000000", Type.National);
```

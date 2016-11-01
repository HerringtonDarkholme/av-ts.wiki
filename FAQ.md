## 1. watch scope

Inside watch function type of (this) is Vue if you do not annotate generic parameter. You might either cast it.

```typescript
// Watched class property @Watch plus declaration and initiation
    @Watch(function (newValue, oldValue) {
        let self = <AddressComponent>this;
        if (newValue == 0)
            self.isNewAddress = true;
        else
            self.isNewAddress = false;
    })
    selectedBillingAddress: string = undefined;
```

or annotate generic parameter

```typescript
@Watch<AddressComponent, string>(function(newVal, oldVal){
  this.isNewAdress
})
```
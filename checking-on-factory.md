example object
```
FactoryGirl.define do
  factory :product do
    name 'test'
  end
end

``` 
when setting breakpoint in the spec file with `byebug`
the following methods can be called on the object to give you more debugging info.

```
product.valid?
```

```
product.errors
```
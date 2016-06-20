Introduced in Ruby 2.3, the `Hash#dig` method supports safe navigation in collections. No more `NoMethodErrors` due to `nil` references.

AntiPattern:

```
name = params[:company][:owner][:name] if params[:company] && params[:company][:owner] && params[:company][:owner][:name]
```

Solution:

```
name = params.dig(:company, :owner, :name)
```

Example:

```
name = { company: { owner: { name: "Tan" } } }

name[:company][:owner][:name]
# => "Tan" 
name[:company][:boss][:name]
# NoMethodError: undefined method `[]' for nil:NilClass
name[:company] && name[:company][:boss] && name[:company][:boss][:name]
# => nil 

name.dig(:company, :boss, :name)
# => nil 
name.dig(:company, :owner, :name)
# => "Tan"
```
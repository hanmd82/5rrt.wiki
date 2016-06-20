Introduced in Ruby 2.3, the `Hash#dig` method supports safe navigation in collections. No more `NoMethodErrors` due to `nil` references.

AntiPattern

```
name = params[:company][:owner][:name] if params[:company] && params[:company][:owner] && params[:company][:owner][:name]
```

Solution:

```
name = params.dig(:company, :owner, :name)
```
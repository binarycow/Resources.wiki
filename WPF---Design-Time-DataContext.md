# WPF - Design Time `DataContext`

* Provides compile-time type safety in XAML for your `DataContext`

## Option 1: Have your `Control` or `Window` create the `DataContext` instance itself, at both compile time and runtime.

This is the easiest option, but it only works if the type you're using as the `DataContext` has a parameterless constructor and can be constructed entirely from XAML...

Example:
```
<Window x:Class="Demo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:demo="clr-namespace:Demo">
    <Window.DataContext>
        <demo:AppViewModel />
    </Window.DataContext>
</Window>
```


## Option 2: Let the WPF designer create a `DataContext` instance for you, at design-time only.  At compile time, you must create and set the `DataContext`.

The Expression Blend namespace (`http://schemas.microsoft.com/expression/blend/2008`), which is usually associated with the prefix `d` for `designer` is used to indicate that XAML constructions should be processed.

The `d:DesignInstance` type has a property `IsDesignTimeCreatable`.  If this is set to `True`, the WPF designer will create an instance at runtime, using the parameterless constructor.  If this constructor contains the necessary property initializers, your designer will show populated controls.


Example:
```
<Window x:Class="Demo.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:demo="clr-namespace:Demo"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        mc:Ignorable="d"
        d:DataContext="{d:DesignInstance demo:AppViewModel, IsDesignTimeCreatable=True}"
        >
</Window>
```

(See also: [d:DesignInstance in Depth](http://jack.ukleja.com/ddesigninstance-in-depth/))


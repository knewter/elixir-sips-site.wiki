This page is for a list of Errata from earlier episodes.  I'll try to update all the early episodes with a link to this page.  I'll put what I know about in here later, but I wanted to provide a place for this stuff to go for now.  Thanks!

## Episode 001 - Introduction and Installing Elixir

This episode was from before there were packages or releases.  I would suggest just doing what's defined in the [Elixir Install Guide](http://elixir-lang.org/install.html).

## Episode 006 - Unit Testing

Syntax change.  This:

```elixir
%r([aeiou])
```

should be this:

```elixir
~r([aeiou])
```

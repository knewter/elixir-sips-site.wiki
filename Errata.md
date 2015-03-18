This page is for a list of Errata from earlier episodes.  I'll try to update all the early episodes with a link to this page.  I'll put what I know about in here later, but I wanted to provide a place for this stuff to go for now.  Thanks!

## Episode 001 - Introduction and Installing Elixir

This episode was from before there were packages or releases.  I would suggest just doing what's defined in the [Elixir Install Guide](http://elixir-lang.org/install.html).

## Episode 005 - Mix and Modules

You'll need to run "elixirc lib/modules_example.ex" to generate the documentation at around the 5:00 minute mark. Otherwise, you'll see an error "ModulesExample was not compiled with docs".

## Episode 006 - Unit Testing

Syntax change.  This:

```elixir
%r([aeiou])
```

should be this:

```elixir
~r([aeiou])
```

## Episode 007, 008, and 009 - Dynamo

Dynamo is a dead end, and I would be flabbergasted if these still work.

## Episode 010 - List Comprehensions

For those who are wondering, lc has been replaced with for. Example:

```elixir
for x <- [1,2,3,4], do: x*2
```

## Episode 011 - Records

Records have been deprecated for Structs in 0.13.0. [http://elixir-lang.org/blog/2014/04/21/elixir-v0-13-0-released/](http://elixir-lang.org/blog/2014/04/21/elixir-v0-13-0-released/)
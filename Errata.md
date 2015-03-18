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

## Episode 012 - Processes

The syntax for sending messages to processes changed.  Instead of `<-` you now `send(pid, message)`.  Here's the example code, with the fix:

```elixir
defmodule Ping do
  def start do
    receive do
      {:pong, pid} -> Process.send(pid, {:ping, self}, [])
    end
  end
end


defmodule PingTest do
  use ExUnit.Case

  test "it responds to a pong with a ping" do
    ping = spawn_link(Ping, :start, [])
    Process.send ping, {:pong, self}, []
    assert_receive {:ping, ^ping}
  end
end
```

## Episode 014 - OTP Part 1: Servers

`use GenServer.Behaviour` should now just be `use GenServer`.

## Episode 015 - OTP Part 2: GenFSM

`GenFSM` is now deprecated.  There are various FSM libraries you might use instead.  I don't have a great suggestion yet, but you might look at [plain_fsm](https://github.com/uwiger/plain_fsm).

## Episode 016 - Pipe Operator

Running Elixir v0.12.5 or later the `%` symbol for sigils was deprecated so use `~` instead.

So `%r` should be entered as `~r` instead: `Regex.split(~r/ /, stripped, trim: true)`
This page is for a list of Errata from earlier episodes.  I'll try to update all the early episodes with a link to this page.  I'll put what I know about in here later, but I wanted to provide a place for this stuff to go for now.  Thanks!

## Episode 001 - Introduction and Installing Elixir

This episode was from before there were packages or releases.  I would suggest just doing what's defined in the [Elixir Install Guide](http://elixir-lang.org/install.html).

## Episode 002 - Basic Elixir

This episode refers to an earlier version of sigils in its Regex example.  The regex line should now be:

```elixir
Regex.replace ~r/[aeiou]/, "Beginning Elixir", "z" # "Bzgznnzng Elzxzr"
```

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

For those who are wondering, `lc` has been replaced with `for`. Example:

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

## Episode 017 - Enum, Part 1

A note from a subscriber:

`Enum.chunks` has become `Enum.chunk` - [https://pragprog.com/titles/elixir/release_info](https://pragprog.com/titles/elixir/release_info)

Likewise `Enum.chunks_by` has become `Enum.chunk_by`

Also Elixir has changed how it prints lists containing ASCII characters. (info: [https://github.com/elixir-lang/elixir/issues/2757](https://github.com/elixir-lang/elixir/issues/2757) )

So in recent versions of Elixir you will get this:

```
> Enum.chunk_by([1, 2, 2, 3, 4, 4, 6, 7, 7], fn(x) -> rem(x, 2) == 1 end)
# [[1], [2, 2], [3], [4, 4, 6], '\a\a']
```

Whereas Josh got:

```
# [[1], [2, 2], [3], [4, 4, 6], [7, 7]]
```

## Episode 018 - Enum, Part 2

A subscriber provided some nice notes re: some differences since this was recorded:

`Enum.first` was deprecated in Elixir v0.12.2:

[Enum] Deprecate Enum.first/1 in favor of Enum.at/2 and List.first/1

Enum.first([1,2,3]) is now . . . List.first([1,2,3])

```
> List.first([1,2,3])
# 1
> Enum.at([1,2,3], 2)
# 3
```

## Episode 0190 - Enum, Part 3

`Enum.zip` will now ignore a tuple if one list is shorter then the other.

```
iex(72)> Enum.zip(1..5, 4..9)
[{1, 4}, {2, 5}, {3, 6}, {4, 7}, {5, 8}]
iex(73)> Enum.zip(1..5, 4..5)
[{1, 4}, {2, 5}]
```

There is also the `Enum.unzip` method.

## Episode 020 - OTP Part 3: GenEvent

The API for GenEvent seems to have changed: [https://gist.github.com/halfdan/65552741fff9103a9c00](https://gist.github.com/halfdan/65552741fff9103a9c00)

`GenEvent.Behaviour` doesn't exist anymore - it's now just `GenEvent`.
 
Also `handle_event` now takes 2 arguments (the 1st argument is the event and the 2nd argument is the state):

```elixir
def handle_event({:hit, amount}, hp) do
{:ok, hp - amount}
end

def handle_event({:heal, amount}, hp) do
{:ok, hp + amount}
end
```

## Episode 022 - OTP, Part 4: Supervisors
### GenServer APIs
`GenServer.Behaviour` doesn't exist anymore - it's now just `GenServer`.

Also, calls to `:gen_server.call` and `:gen_server.cast` should instead be `GenServer.call` and `GenServer.cast`.

The `start_link` definition should now be:
```elixir
def start_link do
  GenServer.start_link(__MODULE__, [], name: :list)
end
```

### Supervisor APIs
`Supervisor.Behaviour` doesn't exist anymore - it's now just `Supervisor`.

Calls to `:supervisor` should instead be `Supervisor`.
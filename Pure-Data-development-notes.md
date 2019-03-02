## Pd: example objects/abstractions in first demo

| Name                             | Vanilla? | Needs (easy fixes in italics)                                |
| -------------------------------- | -------- | ------------------------------------------------------------ |
| `im.generatescale`               | y        |                                                              |
| `im.input`                       | y        |                                                              |
| `im.key`                         | y        |                                                              |
| `im.midiin`                      | y        |                                                              |
| `im.output`                      | y        |                                                              |
| `im.reverb`                      | n        | freeverb~ (yeah, I cheated for now)                          |
| `im.sample`                      | y        | -                                                            |
| `im.scala` & `scala2` (internal) | n        | *counter*, *gate*, *tosymbol*, *fromsymbol*, zl: *iter*, *group*, *len*, *join*, sect, *reg*, *rev* |
| `im.scale`                       | n        | zl: *reg*, *len*, *lookup*                                   |
| `im.sensor`                      | y        |                                                              |
| `im.tunedperc`                   | n        |                                                              |
| `im.tuning`                      | n        |                                                              |

## Tuning/Scala

*Please note: if you got as far as reading this section, there's a possibility that I don't care about microtuning as intensely as you do.  I can dig that. Think I'm mishandling this stuff? Let me know :)*

The framework uses the [Scala](http://www.huygens-fokker.org/scala/) format to retrieve tuning systems, which may be useful for storing scales as well.  This could fit into (or replace) JSON as described below.

Tuning is transferred to a table accessible at audio rate with interpolation if needed (I think this has potential for some subtley freaky modulation sources).

## Reliance on Cyclone library/ current todo list

I would like to make this available to work on [Pd Vanilla](https://stackoverflow.com/questions/14793956/is-there-any-reason-to-use-vanilla-pure-data-instead-of-pd-extended), to simplify the installation procedure and ensure compatibility with [libpd](https://github.com/libpd)-based contexts, e.g. [MobMuPlat](http://danieliglesia.com/mobmuplat/). At present, I use the [Cyclone](https://github.com/porres/pd-cyclone/) library as this makes Pd a lot more accessible to me coming from a Max background.  

I'm looking for ways to recreate the following objects using Vanilla.  Since the addition of new list functionality, some of this is more about breaking out of old habits, so I'll include this as something of a todo list for now.  *Can probably move a couple of the remaining tasks into issues.* I guess it could form part of a useful resource for Max heads in the future. 

- **zl**: I'm pretty sure that all of the below can be handled with the generic list object, but some of these operations desperately need encapsulating
  - I've created a `[for]` object (with argument ++ or --), which takes in a list or integer to create a for loop based on the input/length..this makes patching a bit nicer and a bit more like text-oriented code
  - **zl reg**: more specifically, I use this to retrieve a symbol-based argument within an abstraction. Works fine with `[list store]`
  - **zl group**: (a bit more than) just `[append]` and bang
    - fixed by creating `[list.group]`
  - **zl join**: `[list append]` or `[list prepend]`
  - **zl lookup**: like `[list store]`, with a `get $ 1` message
  - **zl len**: `[list length]`
  - **zl sect**: `[list split]`? — not quite, need to compare..this is the sort of thing that usually gets quite complicated/frustrating in Pd.
  - **zl iter**: recursive `[list split]` with `[until]`? — see serialization example (3) in the help file
    - solved by creating `[list.iter]` - takes argument ++ or -- to iterate up or down through the list (only one entry at a time at present)
  - **zl rev**: probably a combination of `[list split]` and `[list prepend]` as above with iter
    - solved by creating `[list.rev]`
  - **zl rot**: as above
    - solved by creating `[list.rot]`
- **gate** and **switch**: with arguments for multiple inlets/outlets..and that'll mean a bit of scripting. should be ok (I did this loads in Max some time ago, how hard can it be?) but might need to establish a reasonable maximum number.
  - Doesn't seem possible after all, since the examples I've found only take script into sub-patches (or is it possible, knowing the name of the file? e.g. ;pd-testfile.pd obj 200 200 outlet..no!! We start bringing in temporal paradoxes and parallel universes).
  - Perhaps better to prepend indices and route.
- **tosymbol**: is it really just a case of `[list prepend symbol] -> [list trim]`? Or is this stuff actually useful after all? Switching between types in Pd has been a thorn in my side..
- **fromsymbol**: this one is potentially tougher..maybe I don't yet understand how symbols and lists are processed differently in Pd yet.
- **counter**: should be easy enough, certainly the way I use it here..in fact I'm starting to prefer the old-skool float and plus. Pd 101 with added arguments. Also created `[for]` which takes care of a fair bit of the non-realtime counting I need.
- **rampsmooth~**: ugh..this one will be tough to live without, I use this for everything. Maybe look at [source code](https://github.com/porres/pd-cyclone/blob/master/cyclone_objects/binaries/audio/rampsmooth.c) and use something like `[fexpr~]`? I've got as far as some if statements with `$x1[-1`], love it so far.
- **svf~**: unfortunately this is an easy way to make filters with audio modulation inputs that will be similarly difficult to let go.
- **scale**: I think this should be `[expr ($f1 * (($f5 - $f4) / ($f3 - $f2))) + $f4]` but it doesn't handle negative numbers. There was an abstraction included within pd-extended that I'd like to check out.
  - the abstraction was actually from jamoma: `expr ($f1-$f2)*($f4-$f5)/($f2-$f3)+$f4` - this handles negative numbers ok.
  - created `[im.map]` using the above.

Interested in using some Max-style attributes…some potentially useful info [here](https://forum.pdpatchrepo.info/topic/10892/collect-all-arguments-as-a-list/7).

## JSON file format

I'm keen for this to use the JSON format to promote compatibility with other platforms. I use the PuRestJson external available for Pd, which works OK. Considering writing a parser with Vanilla objects, but really, is that going to end well?  

Update: yes, turns out that the `[text]` object is great for this!! Nested structures now working in read mode (still a bit hacky), haven't attempted to format and write a JSON file yet.  The search function looks like it could be quite powerful.

## Message format

This is one of the hardest aspects of this project.  Do we use a mixture of audio and control-rate objects, or try to go exclusively down one of these paths?

My preference is to use as much audio as possible. Using tables helps this a lot.

The main problem is that symbols are important to access (e.g. having the option to put in note names, chords, etc. the way they would usually be written in the outside world).  In designing for the glorious audio-rate sensor inputs available via Bela, we sometimes have to do a bit of conversion across to control rate, in order to access things like arrays of symbols, or if restricted to audio, have a division on a touchscreen fader re-trigger a specific chord.   My experience is that can cause problems - but I don't really understand mode switches yet, for example.

I'm curious as to how other people have approached this situation..perhaps a question to put to the Bela team.

*Note to self - maybe the mobile-compatible objects could briefly drop to a negative signal to signify "change"*

## Accessibility/misc documentation

- Some instructions involving the help browser could be useful, as could Henri Bisognini's autocomplete plugin.
  - The creation system in Automatism is good, but personally I'd rather avoid starting from a template in order to create the items automatically.
- How do we make this screen reader compatible?
- How could we make a symbol-based version?

### Graph on parent

To use or not? Maybe I should fork and try it..

**Pros:**

- Can address some access concerns around contrast, possible colour coding if possible to work out an appropriate panel-like GUI oject.
- Less confusion around differentiation from built-in objects
- Will not open accidentally on click
- Can label outlets and display input meters (*big* advantages here)
- Customisable colour scheme from a central file on load

**Cons:**

- Adds time to object maintenance (so maybe this is something for down the line, once settled?)
- Drawing issues (yeah, now I remember why I have steered away from these)
  - Sub-canvas is automatically drawn over the name of the object, so we need a white space at the top
  - Similarly, need white space of a pixel height in order to display outlet
  - Only one sub-canvas available to draw at a time
  - User resizing canvas breaks design (since extending the sub-canvas resizes the entire representation in the main patch)
- Could get clunky if size gets too large (and they seem to be automatically resize-able by the user)
- Harder to represent on Bela's web-based interface etc.
- Possible conflict with font sizes?

### Other useful stuff

- https://forum.pdpatchrepo.info/topic/10258/loading-a-pure-data-patch-pd-file-within-a-pure-data-patch-pd-file/16


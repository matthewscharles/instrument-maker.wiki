## Background

My intention is to help find a different entry point to instrument creation using sensors.  Access to this is not currently good enough.  Not just within a Disability context, but that's where the focus sits for this project. 

I'm reluctant to use the term "Accessible Music Technology" to describe this project; while I respect others that do, I don't currently think it's all that helpful a label in abstract. I do hope that this will form a move toward "Disabled artist-led music technology": essentially the same idea, but implying a different power relationship.  Having said that, AMT is certainly a context in which some of this project's output will fit. Access or accessibility tend to rely upon openness, and benefit from opportunities for input at every stage of the design process.

So, ideally, this should provide an opportunity/context for someone to approach the problem of creating an instrument, rather than (necessarily) learning a programming language. Conversely, it shouldn't remove access to the underlying code..whether that's through a nicely packaged GUI, or a closed source back end. That's not necessarily the easiest problem to solve!  We're starting to see a bit more of this approach appearing in commercial software; [Max for Live](https://www.ableton.com/en/live/max-for-live/) is a good example.

### Access barriers

What are the barriers to creating digital instruments? What would we call the disabling barriers; i.e. those imposed by society, which place responsibility on an individual to act or change oneself based on a difference or impairment?  

Here are a few that I can think of - would love to have more conversations around this:

- Cost of resources 
- Physical access: assumption of appropriateness of specific interfaces
- Ways to access information
  - Limited formats (e.g. absence of text, screen reader compatibility/audio description, or symbol-based option, pacing of information)
  - Assumption of prior knowledge, cognition, access to education 
- Noise! Long, abstract steps to set up, menus that distract from interactions, the lure of multifunction devices or software
- Diversity in the representation of creators and artists
- Unstable systems (e.g. operating systems that herald new accessibility features but break music software when updated)
- Lack of compatibility with other frameworks that provide access

What so much of this boils down to: lack of options, lack of openness, *the lack of ability to change things and lack of appropriate pathways to learn how*.  

I believe that most of the above applies as much to the creation of resources as it does to consumption. In fact, making a distinction between these acts might be considered problematic in this context.

### Access in workshop settings

In my experience, teaching environments, including less formal workshops, are often quite polarising environments when it comes to expectations of screen-based activity.  A room with a set of consoles can be a welcoming space for some people, but excluding for others. Throw some audio into the mix, and it becomes very difficult for a facilitator to keep track of the different levels of progress in the room.

So how could we make the resources more visible, and collaborative? Although environments like Pure Data might be an ideal way in to audio programming, they do rely quite heavily on focused attention on a screen, and moving between keyboard and mouse. This feels quite jarring compared to contemporary standards of touch-screen based activity (including smartboards).  Furthermore, with a single fixed method of user input, many people without access to these interfaces are excluded.  

### Feedback from early tests

Excluding generic positive feedback: a couple of things that have jumped out so far from the initial demos and videos:

**Feb 2019**

- I think I get a bit intimidated by the form, I often feel like, "how am I supposed to remember all these names?" also the scales and stuff scared me. But that would make more sense to a musical crowd.
- how would I save all the presets?
- at the start that you were effortlessly editing it and I was struck that I wouldn't know what to do. But this is common to max and pd tutorials. So not specific to you. It's what has generally scared me off. Just not knowing the language and not seeing easy ways to get to grips with it, I mean it might be naive of me but when looking at code written out the meaning has always seemed more accessible. You can get a sense of what each part is doing to each other.

### A few considerations in the initial development

Would everyone like to make their own instrument? Does everyone need to? Is it a good use of time?  It's up to the individual to make an informed decision.  But the options should be on the table.  With this in mind, here were a few considerations as I put the first demos together:

- remove obligation to code, but with opportunities to learn and dismantle 
- offer ways to create objects that feel like instruments, rather than controllers: devices that have a direct, local connection between physical input and output, without mediation from a keyboard and mouse (and added costs on that front)
- retain ability to make complex, difficult-to-master instruments
- options for expression beyond pitch, duration, and loudness by default; music is about more than playing notes and chords (obvious maybe, but an "AMT" approach doesn't always look beyond this)
- integrate a variety of tuning systems
- expand access through ability to modify and create derivatives.

### What's Pure Data, why use it this way?

Pure Data is a free, open source, visually oriented programming language. This is also known as dataflow ("the diagram is the program"): on-screen boxes that serve particular functions are joined together, sending messages back and forth, some of which can be sound, which eventually gets sent out to speakers or other things in the physical world.  For musicians, this can fit neatly with familiar notions of arranging mixers, modular synths, and effects pedals, or throwing objects at a drummer to negotiate tempo.

It's not a million miles away from the ["blocks"](https://en.wikipedia.org/wiki/Block_(programming))-type programming currently popular in education, either. I'm interested in how Pure Data can be used in a similar way, but without the complexity of trying to make everything from scratch: getting caught up in "spiders' webs" or a blank screen on day one, or feeling turned away by assumed knowledge of maths etc. — which are the experiences I often observe when teaching this, and reflect my own first steps. One of the beautiful things about Pure Data and similar environments is that they facilitate an exploratory, "let's see what happens when I plug this thing into this other thing" approach.  But we need a good way into that. 

*This is where it gets a bit ranty and controversial, so please bear with me:* the idea that we need to identify as "technically-minded" to access these materials can tacitly reinforce power structures, including but not limited to those formed around Disability. I don't mean to suggest that this is a status or identity that cannot be occupied, but rather that to be labelled as "technically-minded" (or not) often implies access to resources and education from which many people are excluded - in contrast to an inherent aptitude. Not to suggest that everyone wants to create music or instruments at this level either..but why mention this here? 

Among the many options for creating bespoke software, even compared to some text-based languages, Pure Data arguably falls within the more "technical" camp.  With less emphasis on graphics than software like Max, it's a bit more like moving code around than re-plugging guitar pedals.  And it pushes the user into more "code-like" thinking. That's a positive thing in my opinion, but not always the most inviting situation at the start for someone who has hitherto been excluded from these situations.  Furthermore, by engaging with this situation, there is a common problem in that assuming a lack of engagement with technology often implies a need for simplification.  Although there are less ready-made options with tangible musical outcomes to use as a starting point.. once we can find or create the right ones, the experience, the underlying principles, the learning curves, can be similar to other more "accessible" forms of code.  Much like finding ways to teach and learn a musical instrument.

*(And... relax..)* These days, you can find a way to run Pure Data on pretty much anything, within reason: as well as current versions of Linux/Raspbian, Windows, and Mac OS, the most recent version (apparently) still supports Windows XP and Power PC Macintoshes. Libpd and Heavy provide ways to embed it in mobile apps and the web. Not to mention platforms like Bela, which have seen a shift from developing controllers to affordable, portable sensor-based instruments with low latency, and localised sound.

There is an active online community with [forums](https://forum.pdpatchrepo.info/) and a [Facebook group](https://www.facebook.com/groups/4729684494/), where it's possible to discuss problems and ideas.

### About [me](https://twitter.com/matthewscharles) 

I don't identify as a coder, much in the same way that I sometimes don't feel entitled to identify as a musician (I don't know wtf it is I do tbh) but I care enough about this kind of stuff to want to make it.   Plus I have [pretty intense ADHD](http://ardisson.net/a/?p=363)/executive function issues, and find it difficult to let things go.  I wasn't able to complete a secondary school education, and I had to abandon maths and physics, I think mostly due to a lack of concrete context. I had to bash my head against the wall a lot to break into writing code, and still feel like I am missing some fundamental knowledge.  My way into coding was through Max, and later Pd, not because of a desire to engage with technology for its own sake (ok, perhaps if a love of weird noises counts), but because I was dissatisfied with the mainstream tools available, and consistently met people who felt the same way.  I jumped into teaching with these resources quite early on; I failed hard quite a lot before learning the importance of dialog and a solid framework to work through. Through all of this, technology became an invaluable tool to communicate. 

I know that most of what I make could be used by other people, but it's been lacking some sort of unifying practice and documentation. I have certainyl engaged in [openwashing](http://openwashing.org/) in the past, and probably still do so, consciously or otherwise. Not that I believe everyone should be forced to do this...as terrifying and perhaps unneccessary as the idea of making a process like this open, before it's properly organised, might be, I'm tired of hiding projects away, of worrying about competition. I'm equally tired of saying "it'll be open source down the line/when it's tidier/when I know that I can support it". That latter part could be problematic. But that's what reaching out to a community is about, right?

Instrument Maker pulls together material from around fifteen years of lectures, collaborative projects, and artistic output (e.g. [Light Recorders](http://ardisson.net/a/?page_id=440) and [Augmented Gamelan](http://augmentedgamelan.com)).  I'm excited to think that this might form the basis for some much wider collaboration.  Portions of this work were developed with the support of [Drake Music](https://www.drakemusic.org/): e.g. [the Kellycaster](https://rockinpaddy.wordpress.com/) with John Kelly, Gawain Hewitt and others, [DMLab innovation challenges](http://music.britishcouncil.org/news-and-features/2016-10-20/embracing-music-technology-the-dm-lab-challenge), and the [Planted Symphony installation](http://www.drakemusic.org/our-work/artistic-development/projects-commissions/planted-symphony/). Also [instrument building](https://www.youtube.com/watch?v=u2jbe-UZWwo) projects at [Wac Arts](https://www.youtube.com/watch?v=khgLvs59AlU).

Some of this code was originally developed for Max/MSP, and can possibly be made available on request; it's a bit much to develop on the two platforms in parallel right now.  This sits alongside a couple of other projects that live in other repositories: the [Light Recorder Deck](https://github.com/matthewscharles/Light-Recorder-Deck) (for affordable [DMX light control](https://twitter.com/Josonia7/status/1093481504372654080)), and an Accessible Music Technology Framework (an Arduino library with similar aims, currently on hold).  

### Where are the problems with this approach?

This kind of situation can be restrictive, presumptuous, perhaps even patronising. Is this an attempt to define other people's access? An unnecessary simplification?

One of the advantages of working with Pure Data, or similar languages, is that the graphical interface can automatically be part of the code. Many of the musical interfaces we are used to now are more abstract versions of this; see, for example, the drag-and-drop plugin chaining and less-linear-timeline-based interactions that were popularised through [Reason](https://www.propellerheads.com/en/reason) and [Ableton Live](https://www.ableton.com/en/), the latter of which was ~~[originally prototyped in](http://www.roberthenke.com/technology/ableton_live.html)~~ partly inspired by Max.

On a practical level, my own experience of working with similar frameworks (such as the excellent [BEAP](https://www.ableton.com/en/blog/beap-powerful-modules-max-live/) and [Vizzie](https://cycling74.com/articles/introducing-vizzie) collections for Max) has been mixed. They tend to be a little idiosyncratic and difficult to mix with more generic approaches in teaching environments, due to a need for standardised ins/outs and ranges..I can certainly see this as a problem here.

In this proposed framework, in a way, we leave that idea behind; we might test the ideas on screen, with a mouse or keyboard, but that affords certain sorts of interactions..and the act of trying to create a useable interface in itself often leads us back into those spiders' webs.."screen time"..in a way, at this point at least I guess this is less about the playful exploration through code that we might associate with this kind of dataflow/visually oriented setup - but I believe it can lead to more play at the instrument end.  Of course, you may notice some similarities between these objects and the kind of abstractions found in live coding environments like [Tidal Cycles](https://tidalcycles.org/)..there could be an interesting live-patching spinoff to explore.
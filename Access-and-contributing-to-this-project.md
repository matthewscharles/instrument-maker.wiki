# How will people be able to access this / how can I contribute?

It's taking time to package this up in a way that is immediately accessible to more people, without optimising prematurely. For now, I am working with a few collaborators on example projects, and posting video updates when I can, which should at least indicate how it works.  

The code has been tested in some shape or form through workshops and lectures for the last five years, and this remains the most immediate way to try ideas and get direct feedback. Face-to-face interactions are good, but not always accessible nor desirable to everyone..so I'd be up for speaking about how this could also happen long distance (with an optional emphasis on mobile devices rather than physical making).

Once the framework is stable, I will start releasing some packaged examples, video tutorials and "worksheets". At this point it may be possible to make a more open call for collaboration on the underlying framework.

I also have plans to release paid some paid apps to support development of the project, which will not require editing of the code in the same way, but which should ideally be re-creatable with the resources we put online.

#### Where can I learn Pure Data?

Just to clarify: *you don't need to know how to use Pure Data in order to use this framework*. But here are some good resources for when you want to move on:

- http://www.pd-tutorial.com/
- http://aspress.co.uk/ds/pdf/pd_intro.pdf

As a longer term goal, I hope to find ways to make a smooth transition from using the framework by itself to unpacking some of the boxes and working more independently (or combining them with existing, more generic approaches).

#### What's an abstraction? And why not just say "object"?

In simple terms: something that performs a certain function, that is enclosed in a way that frees us up from thinking about how it works. 

This thing has certain parameters that we can play with, so when we make one, rather than opening it up to mess with the insides, we can give it some information to determine how it responds to our interactions.

- [A general definition for computing](https://www.youtube.com/watch?v=L1-zCdrx8Lk)
- [What this means in Pure Data and similar dataflow situations](https://guitarextended.wordpress.com/2012/01/12/tip-use-abstractions-and-sub-patches/)

We could make an analogy with a guitar here. We don't need to know exactly how it works if we just want to pick it up and strum it for the first time.  We don't need to know the physics of how the strings vibrate to tune it and make a chord (well, maybe that's a personal choice, but growing up, I was more interested in how the sound made me feel).

When we set the guitar up, we need to give it some information, e.g. by turning the tuning pegs to a certain set of notes.  We probably only need to do that once.  That affects how we play down the line (the fretting, picking, or messages that we send in, all in relation to what we expect to come out).  Within Pure Data, the way we set up those tuning pegs could be called "arguments".

The difference between abstractions and objects? In practical terms within Pure Data…*abstractions* are made from re-combining visual code, so that they can be opened up, modified, and studied by anyone within the main program, and *objects* are coded in C, in which case we're probably going to need an afternoon and a strong drink of some description to get started.  They can be treated in roughly the same way, but using external *objects* gets messy when we try to move between platforms (for example, trying to run the same setup on a Bela Board or an iPhone).

### Are there other projects like this?

Yes! I am definitely not the first person to do something like this. I'm drawing on the work of others, paticularly ideas from live coding and embedded computing.

Not all dedicated to creating standalone instruments in this way (and by no means intended to be exhaustive), but you might like to check out some of these different angles on similar issues within the open source community:

- [http://automatonism.com/](http://automatonism.com/)
- [http://www.jamoma.org/pd/](http://www.jamoma.org/pd/)
- [https://tidalcycles.org/](https://tidalcycles.org/)
- [https://www.ableton.com/en/blog/beap-powerful-modules-max-live/](https://www.ableton.com/en/blog/beap-powerful-modules-max-live/)
- [https://github.com/dktr0/estuary](https://github.com/dktr0/estuary)
- [https://www.drakemusic.org/blog/becky-morris-knight/making-instruments-in-the-classroom/](https://www.drakemusic.org/blog/becky-morris-knight/making-instruments-in-the-classroom/)
- [https://www.chrisballprojects.co.uk/sensilo-2/](https://www.chrisballprojects.co.uk/sensilo-2/)
- [https://sonic-pi.net/](https://sonic-pi.net/)
- [http://instrumentslab.org/research/accessible-instruments.html](http://instrumentslab.org/research/accessible-instruments.html)
- [https://www.bareconductive.com/shop/touch-board/](https://www.bareconductive.com/shop/touch-board/)
- and of course [http://blog.bela.io/](http://blog.bela.io/)

### I'm new to GitHub. How do I use this?

For now, it might be worth taking a look at this link: [https://www.youtube.com/watch?v=BCQHnlnPusY&list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV]( https://www.youtube.com/watch?v=BCQHnlnPusY&list=PLRqwX-V7Uu6ZF9C0YMKuns9sLDzK6zoiV)
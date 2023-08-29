# NEURON Simulator Hackathon (3rd Edition)

**Schedule:** September 25-28, 2023 (Monday - Thursday), 8:30 AM to 5:00 PM

**Venue:** Yale School of Medicine: Steiner Room, SHM L-210, 333 Cedar St, New Haven, CT


# Program

This is just a proposal to initiate the discussion!

## Monday

**8:30 AM: Welcome (15 mins)**

Welcome & Logistics - Michael & Robert

**8:45 AM: Opening Session (Optional, 30 mins)**

Inviting 2-3 prominent **external** NEURON users/labs to share their NEURON use cases and provide feedback on challenges and wishlists for NEURON's future development. The presentations could have a predefined structure to address specific questions of our interest.

- Talk 1: NEURON Usage @ Allen, Feedback, and Wishlist
- Talk 2: NEURON Usage @ ..., Feedback, and Wishlist

**9:15 AM: Hackathon Goals (15 mins)**

An overview of the proposed technical projects and the objectives for the hackathon. Participants are also welcome to work on other tasks if they haven't proposed a topic.

**9:30 AM - 12:00 PM: Hack (2 hours)**

**12:00 PM - 1:00 PM: Lunch (1 hour)**

**1:00 PM - 4:00 PM: Hack (3 hours)**

**4:00 PM - 4:15 PM: Coffee Break (15 mins)**

**4:15 PM - 4:30 PM: Daily Recap (15 mins)**

A brief summary of each work package, including achievements, challenges faced, and suggestions for smoother progress.

**4:30 PM - 5:00 PM: Lightning Talks (30 mins)**

Brief talks and demos to share knowledge about NEURON development.

- Talk 1
- Talk 2

## Tuesday

**8:30 AM - 12:00 PM: Hack (3.5 hours)**

**12:00 PM - 1:00 PM: Lunch (1 hour)**

**1:00 PM - 4:00 PM: Hack (3 hours)**

**4:00 PM - 4:15 PM: Coffee Break (15 mins)**

**4:15 PM - 4:30 PM: Daily Recap (15 mins)**

**4:30 PM - 5:00 PM: Lightning Talks (30 mins)**

- Talk 1
- Talk 2

## Wednesday

**8:30 AM - 12:00 PM: Hack (3.5 hours)**

**12:00 PM - 1:30 PM: Hackathon Lunch (1.5 hour)**

An extended lunch break, involving all participants of the hackathon.

**1:00 PM - 4:00 PM: Hack (3 hours)**

**4:00 PM - 4:15 PM: Coffee Break (15 mins)**

**4:15 PM - 4:30 PM: Daily Recap (15 mins)**

**4:30 PM - 5:00 PM: Lightning Talks (30 mins)**

- Talk 1
- Talk 2

### Thursday

**8:30 AM - 12:00 PM: Hack (~3 hours)**

**12:00 PM - 1:00 PM: Lunch (1 hour)**

**1:00 PM - 2:00 PM: Hack (1 hour)**

**2:00 PM - 4:00 PM: Presentations (2 hours)**

A short presentation (10-15 mins) covering achievements, current status, and next steps.

**4:00 PM - 4:15 PM: Coffee Break (15 mins)**

**4:15 PM - 4:45 PM: Next Steps / Discussions**

**4:45 PM - 5:00 PM: Closing Remarks**

____________________________________________________________


## Technical topics (ideas):

We think it is better to settle beforehand on a few topics that we think are worth tackling and well suited for the format of a hackathon rather than create a huge list of topics of which most will be left untouched (we're still brainstorming topics, please feel free to add more). These topics could be worked on alone or ideally in pairs to benefit from being together in one place.

### NMODL code generation for NEURON

Currently NMODL code is generated using the old nocmold transpiler. Meanwhile the NMODL Framework has become an extremely versatile and mature modern DSL transpiler for NMODL that we are using successfully for CoreNEURON. We'd like to make it the only transpiler used in the NEURON toolchain, replacing nocmodl. Recently a lot of work has been done to support language features that were left aside initially (cf. [#959](https://github.com/BlueBrain/nmodl/issues/959) and [#958](https://github.com/BlueBrain/nmodl/issues/958). Ultimately we will need to write a new code generator in NMODL (following the model of the CoreNEURON compatible code generator) that will produce code compatible with NEURON. We don't expect that this item can be fully completed and made production ready in the hackathon, but starting this work together, in-person would give us a good initial boost and help solving a lot of the initial questions that will come up.

### Continuation of pythonic API for NEURON

During the 2022 Hackron @Helveg, @ramcdougal, @ferdonline and @nrnhines (see https://github.com/orgs/neuronsimulator/projects/3/views/1?pane=issue&itemId=5659828) started working on improvements for NEURONs Python API. Python has become over the last couple years the preferred interface for driving NEURON models and simulations for many users. While the HOC interpreter will probably have to remain the underlying engine for NEURON, we think that the Python interface should become a first-class citizen and the main programmable interface for NEURON. This item is about building on top of the work that has already been done, extending it and ideally get to a point where we can merge some of the improvements that were started last time.

Some of the issues that are potentially related are documented here:
* https://github.com/neuronsimulator/nrn/issues/1129

The work already done can be found here:
* https://github.com/neuronsimulator/nrn/pull/1858

A useful documentation task that is related can be found here:
* https://github.com/neuronsimulator/nrn/issues/2281

### Code cleanup: dead-code removal, one way to do one thing

NEURON has accrued a lot of legacy and dead code. Over the last couple years various developers have put significant work into code cleanup but there is still a lot to go through. Specifically:

* [Get rid of incompatible licensed code](https://github.com/neuronsimulator/internal/issues/1)
* Remove code paths that are never used and are essentially dead
* Remove disabled code that we know will not be used again or that will be completely replaced in the future (we can always revisit it via the git history)
* Remove branches that we won't be working on anymore, that is abandoned work

### extending work in Olli's data structures

A number of possible next steps have been described here: [Data Structures / Future Work](https://nrn.readthedocs.io/en/latest/dev/data-structures.html#future-work)

### Getting rid of mingw 

Maintaining the code and build process for mingw is a pain. While having a completely native windows build for NEURON is possible, we think that the required work is too involved and might not be worth it. Instead, using Windows Subsystem for Linux ([WSL](https://learn.microsoft.com/en-us/windows/wsl/install)) could be a great solution that would allow us to focus our efforts on maintaining our linux (and the mostly compatible mac) code and dropping all code related to mingw.

The task here would be to work with windows users attending the hackathon to test neuron on WSL, its installation and use and evaluate how usable it is, what could be potential pitfalls and document those. If, with some minor extra work, this is working well could then decide on a timeline to start pushing the new way of using neuron on windows and pushing out mingw support.


### Improving CoreNEURON's file mode: Replace per-rank files with a single file

**Background:** For CoreNEURON execution with the file model transfer, we create up to 4 files for each rank (2 from neuron model, 1 for gap junctions, and 1 for report mapping). This works OK when the number of MPI ranks is small. In large-scale simulations with BBP models, we have seen millions of files: 800 nodes x 40 ranks per node x 32 model building steps x 3 files per rank  = 3,072,000 files! This severely impacts I/O performance on compute clusters.

**Hackathon Goal:**

As part of this task, during the hackathon, we would like to:

- [ ] Change the current implementation (generating 2 to 4 files per rank) to either generate a single file for all ranks or a single file per compute node.


**Preparatory Tasks:**

- [ ] Check the current implementation of the [nrncore_write.cpp in NEURON](https://github.com/neuronsimulator/nrn/blob/5c8c790e90241feb0dabcfa0ef43bac6a7537cd6/src/nrniv/nrncore_write.cpp)
- [ ] Modify the current implementation to calculate the model size precisely
	- 	See variable [part1().rankbytes here](https://github.com/neuronsimulator/nrn/blob/5c8c790e90241feb0dabcfa0ef43bac6a7537cd6/src/nrniv/nrncore_write.cpp#L164)
	-  But, I believe the currently calculated model size is not be complete because 1) we also write some elements in ASCII 2) when we write int/float vector, we also write some extra IDs for error checking

- [ ] So, before the workshop, have a prototype ready to calculate the model size and offset calculation (e.g. can we update `part2()` function so that it can only calculate the size of the model without actually writing?)


## Tutorial topics 

Possible *Lightning talks - 5-10 mins How To*:
 * Refactor src/gnu (https://github.com/neuronsimulator/nrn/issues/1330)
 * Modern C++ idioms used in NEURON
 * Continuous integration
    * live debugging
 * neuron documentation
    * nrn.readthedocs.io
 * neuron building and CI
    * wheel building, pypi, neuron-nightly
    * nrn-modeldb-ci
 * testing
    * how to write
    * how to run one (or a few, see all output, run directly)
    * Python idioms for tests
    * extra coverage resulting from a new test.


Things to look at before Hackathon:
* NMODL sympy and Eigen


## Useful Links

- [NEURON Roadmap](https://github.com/orgs/neuronsimulator/projects/4)
- [Last year's hackathon page](https://github.com/orgs/neuronsimulator/projects/4)
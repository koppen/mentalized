---
title: "Clientside behavior in flowbite-components"
categories:
- flowbite-components
- programming
- projects
description: "Modal, Drawer and Dropdown in flowbite-components need JavaScript. Here's how the Rails gem handles clientside behavior: an opt-in behavior: :stimulus option and a generator that copies Stimulus controllers into your app."
---
So far, [Flowbite Components](https://flowbite-components.substancelab.com) have been able to just ship serverside code and markup. However, the upcoming release contains components that need clientside behavior. To satisfy the need for transitions and behavior we have to dip our toes into the cold and murky waters of JavaScript.

<!--more-->

The upcoming release comes with three new components: [Modal](https://flowbite-components.substancelab.com/docs/components/Flowbite::Modal), [Drawer](https://flowbite-components.substancelab.com/docs/components/Flowbite::Drawer) and [Dropdown](https://flowbite-components.substancelab.com/docs/components/Flowbite::Dropdown). The latter has been sitting in a pull request since August, so it's nice to finally see it merged.

However, all of them have a need for clientside code, which forced a decision I'd been putting off: how much JavaScript should a component library for Rails ship?

## What would Flowbite do?

[Flowbite](https://flowbite.com) itself comes with flowbite.js; clientside behavior for all its components. That's fine if you're all in on Flowbite, but I suspect most Rails developers prefer [Stimulus](https://github.com/hotwired/stimulus) (I know [we](https://substancelab.dk) do, and that matters quite a bit).

I also didn't want the gem to make that decision for you, so we opted for the escape hatch that's always available: Configuration!

## Configuration options

Components that support clientside behavior now take a `behavior:` argument:

- `behavior: :none` is the default. You get Flowbite's own markup and nothing else. Where you go from here is up to you.
- `behavior: :stimulus` hooks the component up to Stimulus controllers that initially behave the same way flowbite.js does.

If you want Stimulus everywhere, set `Flowbite::Components.default_behavior` once in an initializer and stop repeating yourself.

## But bundlers?

I also didn't want to bother with supporting all kinds of bundlers and what have you - these days there's no knowing how clientside code is handled in a Rails application.

So you get a generator that copies the necessary controllers into your app, where you can read them and change them:

    bin/rails generate flowbite_components:behavior modal drawer

It copies every Stimulus controller a component needs, dependencies are up to you to install.

## WDYT?

None of this is released yet. It will be in the next version. If you want to try it before then, point your Gemfile at main and let me know what breaks.

- [Code](https://github.com/substancelab/flowbite-components)
- [Changelog](https://github.com/substancelab/flowbite-components/blob/main/CHANGELOG.md)
- [Docs](https://flowbite-components.substancelab.com/docs/components/Flowbite)

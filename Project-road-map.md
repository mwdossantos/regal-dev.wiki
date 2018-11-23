First and foremost, welcome to the project roadmap. We will be focusing on:

* Describing the project objective

* Running through the process from start to end

* Setting up quotations for each part of that process

# Breaking down the objective

For this project we will be aiming towards a modern, optimized and brand wide consistent web identity for your business. Our objective should be to have a cohesive mass that works well for both your clients and your business. Nowadays a brand's web identity is becoming more and more important. It's of the essence to get _and_ maintain a solid website, when everybody uses their personal devices to browse the web, and thus also your website.

From now on I will refer to the process as the **development phase**.

# Development phase

In our **development phase** we will go through all the different sections of creating your brand's website. We're talking about wireframing, clickable mockups and for example the choice of framework we will be using for the project. Every part of the development phase will be thoroughly explained and documented beneath.

## 1. Designing the project

The first part of the **development phase**. Here we will be focusing on laying the foundation for the website with navigational architecture, design and animations.

### What pages do we need?

When we look at our navigational architecture, we will be making sure the pages we want on the website are minimal, but contain everything the business needs. No unnecessary pages. 

Each page has its unique content which we'll go over:

#### Landing page

Our landing page will contain the most crucial and relevant information. Each user that visits the page will need to feel drawn in by what they see at first.

#### Team page

The teams that are representing Regal will be listed here, offering the visitor to learn more about each team and its players by clicking through them.

#### Store page

Everything that is being offered by Regal can be found here. From shirts to water bottles, they all link to a Metathread store page. This minimizes the amount of backend work needed here.

#### Staff page

The people behind the scenes are just as important for making the engine run and will get their dedicated page including more information about the Regal team.

#### Staff page

Next to having the most important partner on the landing page we will use this page to highlight all of the partners that are important to the business.

> Of course, every page will be as detailed and well thought out as possible, with clear navigational structure and cutting edge design language principles.

### Creating a brand wide styleguide

This is a very important process that we need to do in order to make the business stand out from the crowd. Once designed, the style guide will offer us a rope to hold onto when we jump into designing the website. 

Style guides most of the time include things like **typography**, **colour palettes** and **main design principles**. They will benefit us in the long run as we don't have to rethink certain elements because we have defined them beforehand.

### Redesign of all pages using the consistency of the style guide

Now comes the extra fun part. The design of all the pages. This will cover every page and element that will be on the final website. Keep in mind the style guide we made earlier. It will allow us to reuse our elements/components and keep our development time as minimal as possible while still wielding perfect results. 

Every page will get a top down redesign which in essence means we will design it in its highest fidelity possible. It will look 1:1 like the final built website. 

See the [home page](https://github.com/mwdossantos/regal-dev/blob/master/regal_home_mockup.png).

See the [store page](https://github.com/mwdossantos/regal-dev/blob/master/regal_store_mockup.png).

### Creating clickable mockups

In order to test the navigational structure of the website we will take our designed mockups and turn them into interactive clickable mockups. This means they will give us a great understanding of the actual page navigation and make sure we nail that part before spending multiple hours building a design that's not fun or easy to use.

Clickable mockups can go in extreme detail, with high fidelity animations and `if and else` logic but we won't bother going there as we will have plenty of time to do that in the build process. 

>As you may have noticed, we have now finished the "first" part of the **development phase**. Now that we have actually made the redesign we are ready to start building it.

## 2. Building the project

The second part of the **development phase**. Time to get to work and make this beauty function properly!

### Set up of the GitHub repository and main project hierarchy

You may already have heard about GitHub. In fact, you're reading this on GitHub! It's a beautiful place that gives millions of people access to a easy to use, flexible and safe source control system. 

What's source control? In other words it's all about documenting every change you make to a file and thus giving you a clean history of your development process. 

The reason we will be using this is because it gives us a backup solution as well as a way to easily test our website without any additional tools. The project hierarchy is quite simple. It will consist of our `root` where we host files such as design files, `README.md` and the `/src` folder. The most important folder is the `/src` folder as it will contain our actual website. 

> For now this is enough about the project hierarchy. You can follow it by visiting the [Code](https://github.com/mwdossantos/regal-dev) section of this repository.

### Choosing our toolkit

Because we are talking about quite a "simple" website, we won't be using a specific framework such as React of Angular. These frameworks are great for bigger, scalable websites such as Instagram, but for this website it's overkill and would add an extensive amount to the development time. 

That's not to say we won't be using any frameworks. For example, the Twitter and Instagram feed widgets are also frameworks, not as big, but still frameworks. In other words, the website will be built using custom `HTML`, `CSS` and `JS`(ES6) code.

### Build all pages based on the mockups

Now that we have defined our workflow and tools that we are going to use we will start building the website based on the earlier designed mockups. 

Just like with the style guide we will be creating reusable components/elements that will offer us a non destructive way of working. We don't want to rewrite a button every time we need one, right? 

### Refactor and optimise the codebase

After we have had a long development session, creating the whole website and navigation it's entirely possible that we made a few shortcuts here and there. 

Refactoring the codebase is essential as it will make the website faster, get rid of for example double classes and functions, `CSS` we don't need and more. In layman's terms; getting rid of all the stuff we don't need.

### Finalise the repo and make it ready to deploy

We're almost there! Now that we refactored the codebase it's a lot nicer and easier to read and edit by myself or other developers. 

This section focusses on doing a [Lighthouse Audit](https://developers.google.com/web/tools/lighthouse/#devtools) and SEO test, to see how well it does on Google. This is important for every business, as you want to be found and loaded in light seconds.

### Hosting and  maintaining the deployed website

The website can be easily downloaded from the GitHub once it's done and be hosted on your preferred domain name. That process however, lies outside of the actual development part. 

If you do need my help to transfer the site to a working domain, that is no problem at all. 

The maintenance of the website should be fairly minimal but if there's anything wrong or a update is needed that should be no problem. Once done developing and refactoring the website should be maintainable by most web developers that have an understanding of `HTML`, `CSS` and `JS`(ES6).

# Quote

Every key process in the development phase will be quoted and a total price run down can be found here. 

| Development phase                                              |      Price |
|----------------------------------------------------------------|-----------:|
| Creating a brand wide styleguide                               |   $ 100,00 |
| Redesign of all pages using the consistency of the style guide |   $ 250,00 |
| Creating clickable mockups                                     |   $ 100,00 |
| Set up of the GitHub repository and main project hierarchy     |    $ 25,00 |
| Choosing our toolkit                                           |    $ 50,00 |
| Build all pages based on the mockups                           |   $ 300,00 |
| Refactor and optimise the codebase                             |   $ 100,00 |
| Finalise the repo and make it ready to deploy                  |    $ 25,00 |
| Hosting and maintaining the deployed website                   |    $ 50,00 |
|                                                                |            |
| Total price                                                    | $ 1.000,00 |
Welcome to the HolyDuck wiki!

**HolyDuck is a MariaDB storage engine that allows DuckDB and InnoDB tables to coexist and be joined transparently.**

HolyDuck is my first  significant Open Source Software contribution.  In some ways it's a project to solve very personal problems.  As a Capacity Planner and Data Scientist I need DuckDB inside MariaDB playing nicely with InnoDB tables.  When I first started working with actual code I was kind of resigned to the project falling apart in my hands, like ice cream.  From installing prerequisites to correctly building HolyDuck, each minor fumble I was sure was the end of the project for me.  

A week later this project's code was good enough I was afraid of losing it so created a public repo for it.  A week after that we are at 0.4.0 and supporting mixed-engine joins in MariaDB with InnoDB and DuckDB transparently and my problem space is reduced to quashing bugs as they appear. 

Wow! 

I had the blessing of ignorance in that I thought my project was the first one to get very far and had no idea about the path Alibaba had taken with AliSQL, none. It turns out my ignorance was productive.  Had I known about AliSQL and their structure and limitations Holy Duck would not look like it does and would have taken a very different route.  I'd naturally say "Well if all the smart hardworking people at Alibaba thought mixed engine joins weren't possible I should give up too."  My need was always to have a fast column store analytical engine sharing the table namespace with InnoDB tables, so AliSQL's all-or-nothing approach was a non starter.  

## Development
Let me be up front that almost all of the code in this package is written by Claude.  My contributions were in asking the right questions and structuring the project well for Claude to maintain focus and velocity.  There were a number of times when ChatGPT or Claude discouraged me from exactly the right pathway. Further, I ensure the docs make sense and help others (maybe future me) use HolyDuck. If I brought anything else to this project it is having the heart of a pirate and not taking API descriptions and limitations at face value. 

## MariaDB Plugin Development
Without meaning to be an ungrateful consumer, I do want to share my observations from a post-release standpoint about the MariaDB plugin architecture.  I'm sure others have learned this too but a big limiting factor here is that the plugin API is not fair.  It's tightly bound to an expected InnoDB backend and does not overall look like it has been maintained for a generic 3rd party DB engine.  It very much feels like it's designed to support future InnoDB work.  Injected hints and specific ways in which Maria re-writes certain phrases really demonstrate the difficulty others must feel in attempting to write a new extension.  

## Forks in the Road are Pitfalls
It was really hard not to stare at the MariaDB source code and not want to fork it.  "Argh, ye skallywags, if Maria is speaking gibberish just delete the gibberish.  If you need it later that's what git is for! Argh"  I can also see why it's tempting to do the same thing on the DuckDB side.  With some clever adaptations of DuckDB macros, and experimentations on how MariaDB handles table discovery and function discovery we've been able to work around most of that. 

## Timing
A large part of my own ignorance in this space has to do with not knowing what other project around DuckDB and MariaDB had gained momentum recently. This project started when it did exactly because of current challenges I'm having.  Coincidentally, AliSQL integrated DuckDB in late 2025 and other projects derived from it have also started in the couple of months preceding HolyDuck.  For whatever clumsiness I had using searches and AI prompts I didn't see any of them until I was done, therefore this project is pretty clean slate. No repos besides MariaDB and DuckDB were referenced. 

## Results
I won't say we wouldn't be happy with a future plugin API that was truly fair and not designed for a particular DB engine, but for now with some sleight of hand, judo and leveraging the center of gravity we've pulled off something I am really happy with:  

Highlights: 
- A self-contained plugin without forking MariaDB or DuckDB
- Successfully passes entire TPC-H benchmark suite regardless of where tables are
- A performance envelope as good as DuckDB in many cases which then degrades gracefully as tables are moved to InnoDB

## Future Direction
Honestly this project has matured to the point where I could use it as-is and perhaps others can too. As interest and bugs evolve we'll return to this project! 
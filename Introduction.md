Chances are, if you are reading this, you want to learn how to use Attache. If this is your first language, quite frankly, I suggest a different language, like [Ruby](https://www.ruby-lang.org/en/). The aim of this language is less general purpose than most programming languages, and insufficiently developed to facilitate general programming.

However, if you wish to learn a powerful, succinct, and functional language, then Attache might be right for you.

The follow sections provide insight regarding Attache's design principals.

## A functional language

The ability to easily treat functions as data is crucial to being functional. It is improper to say that functional programming necessitates pure functional programming. To be functional is not to be independent of a global state; this is a ludicrous restriction on programming in general. Pure functional languages are not inherently bad, they just miss out on the advantages gained through stateful programming.

Thus, Attache seeks to maintain such a state in light of functions.
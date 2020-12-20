## Deployment of the agents
Before the game begins, I check for the most valuable pokemons in the map, and deploy an agent next to them.

## Forwarding tables
First I thought on how to make sure my agents go on their way, in the most efficient way. Than I thought about forwarding tables for each node. Before the game even starts, I create for each node a forwarding tables, that tells how far the node is from each edge and which node should my agent go next if he on that node. To create the forwarding tables I used dijksra on each node and used the information of each edge to create them.
Why are they any good? Well, once an agent knows which Pokemon he wants to chase, all he has to remember is the ID of the edge that the Pokemon is located. After that he can just ask each node on his way, where should he go next in order to get to the Pokemon in the fastest way possible.

## Range for fast agents
To make sure a fast agents spends more time where there are no slow agents is key to catching the most pokemons, so slow agents can become fast agents. For that I used to make fast agents prefer to go to areas without slow pokemons. If there are no pokemons in the area he was assigned to he will just go after the closed pokemon to him.
Another use for range for pokemons is once they are all fast, each agent will be assigned to different range in the map. That helps with making sure that they are not stack together, and each area of the map is being watched after when new pokemons arrive.

## Choosing which Pokemon an agent should chase
Thanks to the forwarding tables every agent can easily know which Pokemon he should go after, he just need the id of the edge that the Pokemon is on and he can tell how far the Pokemon is from him. In that way the agent can know easily which pokemon is closest.
Another way of choosing the best pokemon, after choosing a pokemon to chase my agents will avoid the following situation:


![pok](https://user-images.githubusercontent.com/74137570/102720871-abb82d80-42ff-11eb-8c65-2ccd1d27e74f.png)

By doing this:

![pok](https://user-images.githubusercontent.com/74137570/102720882-bbd00d00-42ff-11eb-8040-b841a3dc6ba3.png)


Thanks to these strategies, my agents were very successful at catching as much pokemons as they could.
Here are some of their scores for each level:



![scores](https://user-images.githubusercontent.com/74137570/102721126-8a584100-4301-11eb-9388-33d1ef4c8c66.png)
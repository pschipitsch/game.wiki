The purpose of this article is to document the design and prep for traversing a sea of fire. While written with the Traveller RPG in mind, this should prove easy to implement in other games.

# The Story
The Travellers arrived on Enos to gift the local government with machinery and equipment. While working with the port authority to install new sensor arrays, they picked up a distress signal. Vargr corsairs had struck again, surprising the counterinsurgent Space Vikings garrisoned at a dormant petrochemical plant on the edge of The Fire Sea. A few Sword Worlders managed to escape, but many more are presumed to be captured or worse. The Travellers hashed out a plan to infiltrate the facility and neuter the Vargr corsairs once and for all.

# The Encounter
The Fire Sea is described as 400km of thick black tar that oozes to the surface and stains the land all around. It also sports pillars of flaming methane and can fling huge boulders through the air leaving a fiery trail of thick oil. To ensure a stealthy approach to the facility, the Travellers just need to cross this death trap at low altitude and low speed!

# The Map
To minimize my workload, I selected **Hexcrawl-Region-11x10.pdf** from https://gm-lazarus.itch.io/hexcrawl-sheets as my starting point. From there, I needed to make two small changes: remove the second page and invert black and white. I used https://www.gimp.org/ for the latter.

To invert:
1. Draw a box around the image using rectangle select.
1. Right click inside the selection.
1. In the context menu click Colors>Invert. 

<img width="800" alt="invert" src="https://github.com/pschipitsch/game/assets/7145478/80575f3b-cf15-473a-90f7-075b849c9fdc">

# Some code
Initially, I thought to roll dice at the table to determine where the pillars appear each round. While that did sound fun, I couldn't think of a way to do it that meets all of my requirements:

1. Randomly generate 1 to 3 coordinates for a pillar of fire each round.
1. If the same result occurs more than once in a single round...goodness gracious!
1. Do it quickly.

I used the Ruby programming language just because I had it handy:
```
row = (1..10).to_a
col = ('A'..'K').to_a
col_part = col.partition { |val| col.index(val).even? }

def pillars_of_fire(row, col_part)
  pillar_coordinates = []
  (rand(1..3)).times do
    numeric = row.sample
    alpha = numeric.odd? ? col_part.first.sample : col_part.last.sample
    pillar_coordinates << [alpha, numeric]
  end
  puts 'Flaming boulder!' unless pillar_coordinates == pillar_coordinates.uniq
  pp pillar_coordinates
end
```
# VTT
I loaded up the map in https://www.owlbear.rodeo/, ran the pillar generator a few times (sadly, no flaming boulders :(), toggled vis on some red hexes, and was all set for game night.

<img width="800" alt="the fire sea" src="https://github.com/pschipitsch/game/assets/7145478/c74fed44-3fa6-41ef-b3bf-1fa04dbaf296">

# Wrap-up
The Travellers made it across The Sea of Fire unscathed...this time. Now, there's some movement high up on a tower and a hostile G/Carrier vectoring towards the the facility. What do you do?

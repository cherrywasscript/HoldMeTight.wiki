I have tried to make this readable but it is mostly just a big list apologies 
this list includes all main features but is likely not exaustive as i may have missed some minor features that I forgot to note down
List of features as of 0.6.0-Alpha:

- size remotes for changing the size of entities, 3 tiers each adding extra range and new features

- potions of growth and shrinking

- the ability to add entities that are at least 1/4 of your height to your inventory, this shows them being carried by you and the position they are 
carried is dependant on their location in your inventory

- entities carried by players are immune to all forms of damage to prevent stray arrows and explosions being a nusence

- interactions in the world based on your current size

    - When big:
        - entities make driplips fall faster at 2x and above
        - entities cannot be slowed by cobwebs at 2x and above
        - entities can move through and not be damaged by sweetberry bushes at 4x and above
        - entities can freely move through leaves at 4x and above
        - entities are not slowed by walking over honey or slime at 4x and above
        - entities are immune to fire damage at 4x and above
        - entities are immune to the chilling effects of powdered snow at 4x and above

    - When small:
        - entities below a configurable size (default : 1/20) can use the custom item "paper wings" which function identically to an elytra but can be crafted with just some paper slime and string to allow for more convinent movement
        - entities do not make dripleafs falls at 1/16 and below
        - entities do not produce particles below a configurable size (default : ) as they are not scaled and therefore get very annoying
        - entities do not fall into powdered snow at 1/16 and below
        - entities cannot be heard by skulk entities at 1/10 and below
        - entities can move freely through cobwebs at 1/16 and below
        - entities can climb any "climbable block" (currently blocks with the tags: dirt, sand, wool, or wool carpet) at 0.8x and below
        - entities can swim in cauldrons so long as they can fit inside
        - entities can climb any block (as well as other entities though this is still quite buggy on servers from my testing) while holding a slimeball and at 0.8x and below
        - entities cannot trigger or interact with numerous redstone related items when at 1/10 or below, these are: cannot trigger pressure plate; cannot activate buttons; cannot pull levers; cannot open doors
        - entities have new collision with items that do not usually have collision or have more simple collisions while at certain sizes and below

            - at 1/5 and below entities now have collision with Buttons, Torches and signs. they have changed collision with fences so they can now move through the gaps in them and changed collision with wall hanging signs to more accurately fit their model and finally they no longer collide with leaves

            - at 1/10 and below entities have collision with pressureplates matching the pressureplate model


- along with those interactions mining speed, damage dealt, and damage taken all scale based on entity scale (these can each be toggled off using a config but are on by default)

- using the preference menu key (default "]") you can currently set your maximum, minimum and default sizes. any scaling done by this mod will then not take you past your maximum or below your minimum and any "reset size" function done by this mod such as with the remotes will return you to your set default

- adds placing of glass bottles and the storing of entities inside of them while placed
## What is Actor?
In short, Actor is an object on map. It could be an item, furniture, monster or player.

## Basic class diagram
Actor is composed of basic data like name, coordiantes, color, or character on map and ActorFeatures. Those data are not stored in Actor class, but in ActorDB, which i will describe later. 

<p align="center">
<a href="http://lonski.pl/img/amarlon/actor_structure.png" target="_blank"><img src="http://lonski.pl/img/amarlon/actor_structure.png" width="500"></a>
</p>

## Actor Features
Actor behaviour and purpose is described by Actor Features. 

* _Pickable_ - it is "something that can be picked". It contains methods that allow to pick, drop and use the actor. Examples: a potion, a scroll, a corpse.

* _Container_ - it is "something that can contain other actors". It can store other "pickable" actors. A "pickable" actor can be mixed with "container", creating for example a sack or bag. On the other hand, a chest or a wardrobe is not "pickable" but can be "container".

* _Fighter_ - it is "something that fights, can attack and can be killed". It implements methods like attack(), takeDamage(), die(). It also storres D&D "character sheet". NPCs and MOBs are Fighters.

* _Ai_ - it is "something that updates". Every turn Actors that contains some Ai are updated, so some action can be performed.

* _Openable_ - it is "something that can be opened or closed". For example doors or a chest. After opening closed doors morphs into an openned doors, and chest displays content.

**Things to remember of, when implementing new Actor Feature**
* extend ActorParser, ActorParser::parseContainer
* extend Container::Create
* extend Actor, Actor::isEqual, Actor::clone
* extend MapGateway::overwriteActorFeatures
* extend ActorDB::get<new feature>, ActorDB::loadActors

## Actor DB

This object parses xml file and storres information about actors. Actor class accesses ActorDB on data get calls. It provides plain data and actor features for particural ActorType.
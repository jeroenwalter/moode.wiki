# Collections

## Purpose:
To allow moOde to operate on a selectable subset of the MPD library.

## Why?
I have a large library, consisting of several (i.m.o.) disjunct sub-libraries, that I want to use moOde with (instead of having several rpi's with moOde or several mpd instances, which moOde doesn't support).
For instance, when browsing the albums list, when I'm not in the mood for classical or jazz music, I don't want to see any classical or jazz album scrolling by.
I also don't want to search as I don't know yet what I want to listen to, I'm more of a discover-some-music-while-scrolling guy.
I may also have a set of favorite albums, or rather, multiple sets of favorite albums. 
For instance, suppose I want music from Jean-Michel Jarre and the Beatles and 
I also don't want to pollute the music files with extra tag information for the purpose of filtering files based on for example a comment field, as that is too inflexible.

# Implementation
moOde uses the libcache_all.json to cache ALL files from MPD. This json file is sent to the browser and is the basis for all UI interactions like album list, search, folder view, tag view.
This means, that if you change the content libcache_all.json to only have a subset of the MPD library, then effectively you have all moOde functionality on the subset.
This is how collections work, they switch the libcache_all.json file with another libcache_all.json containing only the files from the subset.

## How?
By creating 'collections' that represent a subset of the library.
A collection can be created via the following methods:
- a form with filters (like the search form)
- a playlist (convert playlist to collection)
- a folder (populate collection from folder)
- a search result

## Auto update the collection
If the collection has one or more filters/searches, then the content of the collection is updated if the library is updated.
This is implemented by deleting the cached json files, forcing the files to be regenerated once the collection is activated, hence running the filters/searches again.
  
## What is it not?
A collection is not a playlist.
A collection merely is a subset of the library.
Playlist functionality in moOde is not changed by the collections feature in any way.

A collection is not a smart playlist. (because a collection is not a playlist...)
Smart playlists typically have some logic to automatically add songs to a playlist based on some criteria.
However, as a collection is regenerated when the library is updated, you may think of the collection as a smart collection.


## Current limitations / problems in moOde:
- search results can not be saved
- only 1 favorites list
- only individual songs can be added to the favorites list or a playlist instead of entire albums

# Todo / wishlist
- unit test
- set default collection
- add folder to existing/new collection
- add album to existing/new collection
- add search results to existing/new collection
- activate collection
- show collections
- create empty collection
- delete collection
- manually regenerate collection (don't know why though)
- add image to collection (where whould we show it though?)
 





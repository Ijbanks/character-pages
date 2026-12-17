## API
https://rickandmortyapi.com/api/character?page=1 

## How paging works
- Page says which page to send;
- It adds 1 page 
- let totalPages = Math.ceil(data.info.count / 20);
- We disable the buttons when page reaches a certain number

## Live site
https://ijbanks.github.io/character-pages/
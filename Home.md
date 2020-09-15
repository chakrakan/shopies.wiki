Welcome to the shopies wiki!

Web Development

We’re looking for Web Developers who will work closely with the software engineering team, designers and product managers to not only make incredible merchant-facing products, but also developer-facing tools. Our Web Developers use modern technologies and frameworks like **Typescript, React, GraphQL and Apollo** to develop large front-end web applications that scale and perform well on all devices. Ruby on Rails is used to add and modify controllers, models, views, and integrating front-end code into a Rails application.

### Resources to refer to

- https://polaris.shopify.com/components/
- https://www.pluralsight.com/guides/optimizing-data-fetching-in-react
- https://css-tricks.com/debouncing-throttling-explained-examples/
- https://github.com/RasCarlito/axios-cache-adapter
- https://www.apollographql.com/docs/react/caching/cache-configuration/
- https://medium.com/@timothyde/setting-up-autocomplete-with-react-apollo-graphql-and-ant-design-5ce650623bb7
- https://www.apollographql.com/docs/react/api/link/apollo-link-rest/#gatsby-focus-wrapper
- https://www.apollographql.com/docs/react/development-testing/static-typing/
- https://www.youtube.com/watch?v=WpvIihorarA
- https://www.apollographql.com/blog/reducing-our-redux-code-with-react-apollo-5091b9de9c2a/
- https://graphql.org/learn/schema/
- https://www.apollographql.com/docs/react/data/queries/#executing-queries-manually
- https://www.apollographql.com/docs/tutorial/queries/#the-usequery-hook
- https://stackoverflow.com/questions/48046061/using-lodash-debounce-in-react-to-prevent-requesting-data-as-long-as-the-user-is
- https://reactjs.org/docs/hooks-reference.html#useeffect
- https://lodash.com/docs/#debounce
- https://stackoverflow.com/questions/52504748/debouncing-search-input-onchangetext
- https://usehooks.com/useDebounce/
- https://www.pluralsight.com/guides/how-to-statically-type-react-components-with-typescript
- https://www.robinwieruch.de/local-storage-react
- https://github.com/typescript-cheatsheets/react
- https://reacttraining.com/blog/useEffect-is-not-the-new-componentDidMount/
- https://stackoverflow.com/questions/477816/what-is-the-correct-json-content-type
- https://stackoverflow.com/questions/52895277/async-api-call-inside-foreach-loop
- https://www.livechat.com/typing-speed-test/#/
- https://mherman.org/blog/dockerizing-a-react-app/
- https://svg2jsx.com/
- https://medium.com/trabe/react-useref-hook-b6c9d39e2022
- https://docs.docker.com/engine/reference/builder/
- https://docs.docker.com/compose/compose-file/

### Design Values/Principles guidelines

- https://svg2jsx.com/
- https://principles.design/examples/shopify-principles
- https://polaris.shopify.com/foundations/experience-values
- https://www.react-spring.io/docs/hooks/api
- https://polaris.shopify.com/design/colors


### Issues Ran into

- keeping track of ALL the states + rules in place. [xd](https://imgur.com/lfzKzUU)
- https://github.com/Shopify/polaris-react/issues/83
- https://github.com/apollographql/react-apollo/issues/3830
- literally learning TypeScript & React as I go 😑
- learning GraphQL as I go
- [#11](https://github.com/chakrakan/shopies/issues/11)
- https://github.com/Shopify/polaris-react/issues/2396
- save default list/or any list -> info doesn't appear because url is getting checked (fixed)

### Considerations & Tests Performed

- Avg typing speed of a user is 40 words per minute - keeping debounce rate at 800ms for typing search results
- Adding users
- Removing a nomination or two -> adding user after
- Url check when > 5 nominations are manually passed in 👀
- Url check when adding multiple space/weird characters for names (like query stuff `?`, `=`, `,` etc)
- Test for text guide disappearing on 5 nominations
- Test for blank state for listname & user name
- toast sets stuff twice (fixed - don't put stuff in toast callback duh)
- check blank assignment for localstorage
- test repeated pinning, sharing (spam dat)

Ok so why localStorage instead of other stuff???  
 
- Because demonstrating I can work with it also it's super easy to use and gets the job done
 
And why not save stuff upon closing tab or quitting browser?

- use case wise -> it's only 5 nominations. 
- If you were to lose it, you can come back and renominate from memory (unless you're the star to the remake of Christopher Nolan's Memento).   
- Were this 100 nominations+ makes sense to do that but otherwise, don't want to constantly write/remove to/from localStorage upon every nomination like its a CRUD db unless the user needs it - plus following principles and guidelines in docs

So what's up with URL stuff?
- it's a hacky approach but it works ✨
- I didn't think for the scope of this project, I would need to spin up a dedicated back-end express/next server w/ a db like postgres and didn't want to meddle with storing all that stuff. I knew i could just meddle with browser functions and mess with window.history and window.location stuff (not DOM manipulations because... React, and also my soul will cry). Wanted to spend more time learning client side stuff since I can usually spin up backends and APIs just fine but always had barebones front-end to go with it 😅
- plus shopify does have a split for a separate back-end challenge so i'm keeping things strictly client-side... if they wanted backend here i feel they wouldn't ask for it separately but i may be wrong ¯\_(ツ)_/¯

### Commands

Docker run development server with polling for development within container

```
docker run \
    -it \
    --rm \
    -v ${PWD}:/app \
    -v /app/node_modules \
    -p 3001:3000 \
    -e CHOKIDAR_USEPOLLING=true \
    shopies:dev
```

Run the application standalone

`docker-compose -f docker-compose.prod.yml up -d --build`

Or pull the production build image from Docker Hub and run it

`docker pull chakrakan/shopies:prod` && `docker run -p 1337:80 -d chakrakan/shopies:prod`
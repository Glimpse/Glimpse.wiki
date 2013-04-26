To add Glimpse to a page,
you need to include [`glimpse.js`](https://github.com/Glimpse/Glimpse/blob/master/source/Glimpse.JavaScript/glimpse.js) on the page.
This loads the Glimpse client,
which can then be activated by clicking the Glimpse icon in the bottom-right corner.
If you just include `glimpse.js`,
Glimpse won't have any data to show.
As a simple example,
the following JavaScript will create a **Request** tab in Glimpse,
populated with data from `window.location`:

```javascript
glimpse.data.initData({
    data: {
        "Request": {
            name: 'Request',
            data: {
                url: location.href,
                protocol: location.protocol,
                host: location.host,
                pathname: location.pathname,
                search: location.search,
                hash: location.hash
            }
        }
    }
});
```

You can see [other examples of how to pass data into the Glimpse client over here](http://mwilliamson.github.io/glimpse-client-examples/).
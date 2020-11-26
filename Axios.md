## 1. Axios issue with sending array as query params:

Recently, we were having issues in Volkswagen project, while sending articleIds array as query params, it was turning out like this:  
https://stagingapi.whynot.earth/api/v0/volkswagen/jumpstart/2020-05-21T03:30:00/preview?articleIds[]=216&articleIds[]=220&articleIds[]=219  
while it should have looked like this:  
https://stagingapi.whynot.earth/api/v0/volkswagen/jumpstart/2020-05-21T03:30:00/preview?articleIds=216&articleIds=220&articleIds=219

The solution is to use a paramsSerialiser, it's mentioned in the docs like this:
_`paramsSerializer` is an optional function in charge of serializing `params`_
(e.g. https://www.npmjs.com/package/qs, http://api.jquery.com/jquery.param/)
```js
  paramsSerializer: function(params) {
    return Qs.stringify(params, {arrayFormat: 'brackets'})
  },
```

In our implementation, it looks something like this:
```js
update_preview_link({ state }, payload) {
      if (payload === '') {
        state.preview_link = payload;
        return false;
      }
      const data = {
        params: {
          date: state.selected_plan.dateTime,
          articleIds: state.selected_articles.map(article => article.id)
        }
      };
      JumpStartService.preview(data.params, {
        paramsSerializer: params => {
          return qs.stringify(params);
        }
      }).then(response => {
        state.preview_link = response;
      });
    },
```

For further reading, please refer [this](https://github.com/axios/axios#request-config).

## 2. Interceptors

```js
// axios interceptors
[httpClient, bidClient].forEach(client => {
  client.interceptors.response.use(
    res => res,
    err => {
      let status = err.response?.status;

      if (status === 404) {
        router.push({
          name: 'Error',
          params: { status: status, message: 'Page not found' }
        });
      } else if (status !== 401) {
        store.dispatch('snackbar/show', {
          type: 'error',
          messageBold: status,
          message: err.response?.data?.detail || err.message
        });
      } else {
        console.log('User is not authenticated');
      }

      throw err;
    }
  );
});
```
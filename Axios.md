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

## 3. JWT access and refresh using `axios-auth-refresh` package

```js
/* eslint-disable no-console */
import axios from 'axios'
import store from '@/store'
import createAuthRefreshInterceptor from 'axios-auth-refresh'

// httpClient for user related authenticated routes
export const httpClient = axios.create()

export function httpClientSetToken (payload) {
  httpClient.defaults.headers.common.Authorization = `Token ${payload}`
}
export function httpClientRemoveToken () {
  delete httpClient.defaults.headers.common.Authorization
}

// calendarClient for calendar service
export const calendarClient = axios.create({
  baseURL: process.env.VUE_APP_CALENDAR_API_URL
})

export function calendarClientSetJWT (payload) {
  calendarClient.defaults.headers.common.Authorization = `Bearer ${payload}`
}
export function calendarClientRemoveJWT () {
  delete calendarClient.defaults.headers.common.Authorization
}

export function JWTRefresh () {
  return httpClient.post(
    '/api/token/refresh',
    {
      refresh: localStorage.getItem('iam-refresh')
    },
    { skipAuthRefresh: true }
  )
}

// Function that will be called to refresh JWT authorization
const refreshJWTLogic = () =>
  JWTRefresh()
    .then(response => {
      const access = response.data.access
      localStorage.setItem('iam-access', access)
      calendarClientSetJWT(access)
      return Promise.resolve()
    })
    .catch(() => {
      store.dispatch('account/logout')
    })

// Instantiate the interceptor (you can chain it as it returns the calendarClient instance)
createAuthRefreshInterceptor(calendarClient, refreshJWTLogic, {
  statusCodes: [401, 403]
})
```
Something to note, all the requests that are being watched, they need to return promises.
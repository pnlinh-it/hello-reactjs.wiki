## [Using Middleware to Enable Async Logic​](https://redux.js.org/tutorials/essentials/part-5-async-logic#using-middleware-to-enable-async-logic)

<img width=600 src="https://user-images.githubusercontent.com/11713395/138590654-01bc00ea-3520-4f96-8bf4-8e7d39daf172.gif" />



- There are many ways:
  - Use [redux-thunk](https://github.com/reduxjs/redux-thunk): Called with `(dispatch, getState)` as its arguments
  - Using `createAsyncThunk` from RTK (wrapper of redux-thunk)
  - Using `createApi` from RTK.
- [What is middleware](https://redux.js.org/tutorials/fundamentals/part-4-store#middleware)
- By itself, a Redux store doesn't know anything about async logic. Any asynchronicity has to happen outside the store.
- But, what if you want to have async logic interact with the store by dispatching or checking the current store state? That's where Redux middleware come in. They extend the store, and allow you to:
  - Dispatch actions and check the store state, while keeping that logic separate from your UI.
  - Execute extra logic when any action is dispatched (such as logging the action and state)
  - Pause, modify, delay, replace, or halt dispatched actions

- The most common async middleware is redux-thunk. Redux Toolkit's `configureStore` function automatically sets up the thunk middleware by default



### Using `redux-thunk`
- [What is a Thunk](https://daveceddia.com/what-is-a-thunk/): The word "thunk" is a programming term that means "a piece of code that does some delayed work".
- [Thunk and async logic](https://redux.js.org/tutorials/essentials/part-5-async-logic#thunks-and-async-logic)
- [Fetching Todos from a Server​](https://redux.js.org/tutorials/fundamentals/part-6-async-logic#fetching-todos-from-a-server)

Thunks may have async logic inside of them, such as setTimeout, Promises, and async/await. This makes them a good place to put AJAX calls to a server API.

A thunk function will always be called with `(dispatch, getState)` as its arguments, and you can use them inside the thunk as needed.:
```js
const exampleThunkFunction = (dispatch, getState) => {
  const stateBefore = getState()
  dispatch(increment())
}

store.dispatch(exampleThunkFunction)
```

For consistency with dispatching normal action objects, we typically write these as thunk action creators, which return the thunk function:

```js
const logAndAdd = amount => {
  return (dispatch, getState) => {}
}

store.dispatch(logAndAdd(5))
```

Thunks are typically written in "slice" files. `createSlice` itself does not have any special support for defining thunks, so you should write them as separate functions in the same slice file. 

### Using `createAsyncThunk`
- [Loading Posts​](https://redux.js.org/tutorials/essentials/part-5-async-logic#writing-async-thunks)
- [`createAsyncThunk` Typescript](https://redux-toolkit.js.org/usage/usage-with-typescript#createasyncthunk)
- [`createAsyncThunk` API docs](https://redux-toolkit.js.org/api/createAsyncThunk)

Redux Toolkit provides a `createAsyncThunk` API to implement the creation and dispatching of these actions, and we'll look at how to use it shortly. `createAsyncThunk` accepts two arguments:
* A string that will be used as the prefix for the generated action types
* A "payload creator" callback function that should return a Promise containing some data, or a rejected Promise with an error

```js
// https://redux.js.org/tutorials/essentials/part-6-performance-normalization#notifications-slice
// const {dispatch, getState} = thunkAPI
export const fetchPosts = createAsyncThunk('posts/fetchPosts', async (parameters, thunkAPI) => {
  const response = await client.get('/fakeApi/posts')
  return response.data
})

const postsSlice = createSlice({
  name: 'posts',
  initialState,
  reducers: {},
  extraReducers(builder) {
    builder
      .addCase(fetchPosts.pending, (state, action) => {
        state.status = 'loading'
      })
      .addCase(fetchPosts.fulfilled, (state, action) => {
        state.status = 'succeeded'
        // Add any fetched posts to the array
        state.posts = state.posts.concat(action.payload)
      })
      .addCase(fetchPosts.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.error.message
      })
  }
})
```

Checking Thunk Results in Components 

```js
// https://redux.js.org/tutorials/essentials/part-5-async-logic#checking-thunk-results-in-components
await dispatch(addNewPost({ title, content, user: userId })).unwrap()
```
### Using `createApi`
- [Basic](https://redux.js.org/tutorials/essentials/part-7-rtk-query-basics)
- [Transform response](https://redux.js.org/tutorials/essentials/part-8-rtk-query-advanced#manipulating-response-data)
- [RTK query overview](https://redux-toolkit.js.org/rtk-query/overview)





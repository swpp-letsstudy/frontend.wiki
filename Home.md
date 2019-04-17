Welcome to the frontend wiki!
-----
# How to use Redux with axios, redux-pender

 여러 Component에서 사용하고 싶은 state, function들을 redux store에 넣고 (reducer의 initial state와 handling하는 state들의 property에 추가) action, actionType을 추가한 후 사용할 Component에서 connect를 통해 묶는다.
 createAction은 받은 인자들을 action형태로 바꿔주는데 첫 번째 인자로는 type을 받고, 두 번째 인자로 function을 받는데 이 function의 return 값이 action의 payload에 들어간다. 라고 생각하였으나 헷갈리는 상태
 handleActions 함수의 경우 reducer를 만들어주는데 비동기함수인 경우 아래와 같이 pender를 써준다. 이후 여러 reducer들을 combineReducer를 통해 합쳐서 export 해준다.
```javascript
const myReducer = handleActions({
  [ACTIONTYPE]: (state, action) => {...}, // 동기함수

  ...pender({                             // 비동기함수
    type: [ACTIONTYPE],
    onSuccess: (state, action) => {...}
  })

}, initailState)                          // state 초기화
```

### store/actionTypes.js
```javascript
export const SYNC_ACTION = 'SYNC_ACTION'
export const ASYNC_ATCION = 'ASYNC_ACTION'
```

### store/actions.js
```javascript
import axios from 'axios'
import { createAction } from 'redux-actions'
import * as ACTION_TYPES from './actionTypes'

const _syncAction = str => str
const _asyncAction = url => axios.get(url)

export const syncAction = createAction(ACTION_TYPES.SYNC_ACTION, _syncAction)
export const asyncAction = createAction(ACTION_TYPES.ASYNC_ACTION, _asyncAction)
```

### store/reducer.js
```javascript
import { combineReducers } from 'redux'
import { handleActions } from 'redux-actions'
import { pender, penderReducer } from 'redux-pender'
import * as ACTION_TYPES from './actionTypes'

const initialMyReducerState = {
  str: '',
  getData: '',
}

const myReducer = handleActions({
  [ACTION_TYPES.SYNC_ACTION]: (state, action) => {
    return Object.assign({}, state, {
      str: action.payload,
      getData: state.getData,
    })
  }
  ...pender({
    type: ACTION_TYPES.ASYNC_ACTION,
    onSuccess: (state, action) => {
      return Object.assign({}, state, {
        str: state.str,
        getData: action.payload,
      })
    },
  }),
}, initialMyReducerState)

export default combineReducer({
  myReducer,
  pender: penderReducer,
})
```

### component/MyComponent.js
```javascript
import React, { Component } from 'react'
import { connect } from 'react-redux'
import * as actions from '../store/actions'

class MyComponent extends Component {
  render() {
    const { str, getData, syncAction, asyncAction } = this.props
    syncAction('Hello World!')
    asyncAction('http://localhost:8000')
    return (
      <>
        {str} {getData}
      </>
    )
  }
}

const mapStateToProps = state => ({
  str : state.myReducer.str,
  getData : state.myReducer.getData,
})
const mapDispatchToProps = dispatch => ({
  syncAction : (str) => dispatch(actions.syncAction(str)),
  asyncAction : (url) => dispatch(actions.asyncAction(url)),
})

export default connect(mapStateToProps, mapDispatchToProps)(MyComponent)
```
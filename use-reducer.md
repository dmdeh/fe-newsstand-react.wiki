```js
export function Press() {
  const [state, dispatch] = useReducer(reducer, initialState);

  const [media, setMedia] = useState("allMedia"); /** all, subscribed */
  const [viewType, setViewType] = useState("grid"); /** grid, list */
  const [currentPage, setCurrentPage] = useState(0);
  const [news, setNews] = useState([]); /** news data */
  const [subNews, setSubNews] = useState([]); /** subscribed news data */

useEffect(() => {
    fetchData("http://localhost:3000/api/channels", setNews);
  }, []);

  return (
    <PressWrap>
      <PressHeader
        media={media} setMedia={setMedia}
        viewType={viewType} setViewType={setViewType}
        setNews={setNews} setSubNews={setSubNews}
      />
      <PressContent
        media={media}
        viewType={viewType}
        news={news}
        subNews={subNews}
      />
    </PressWrap>
  );
}}
```
이런 복잡한 상태관리와 하위 컴포넌트에 계속 전달해줘야하는 불편함 때문에 reducer을 사용했봤다.
reducer에 상태변경을 맡기고, dispatch라는 매개체 역할의 함수를 전달하는 방식.

```js
const initialState = {
  media: "allMedia", /** all, subscribed */
  viewType: "grid", /** grid, list */
  currentPage: 0,
  news: [], /** news data */
  subNews: [] /** subscribed news data */
};

function reducer(state, action) {
  switch (action.type) {
    case 'SET_MEDIA':
      return { ...state, media: action.payload };
    case 'SET_VIEW_TYPE':
      return { ...state, viewType: action.payload };
    case 'SET_CURRENT_PAGE':
      return { ...state, currentPage: action.payload };
    case 'SET_NEWS':
      return { ...state, news: action.payload };
    case 'SET_SUB_NEWS':
      return { ...state, subNews: action.payload };
    default:
      return state;
  }
}

export function Press() {
  const [state, dispatch] = useReducer(reducer, initialState);

  useEffect(() => {
    fetchData("http://localhost:3000/api/channels", data => {
      dispatch({ type: 'SET_NEWS', payload: data });        //  리듀서 함수에게 전달되는 액션
    });
  }, []);

  return (
    <PressWrap>
      <PressHeader
        setMedia={media => dispatch({ type: 'SET_MEDIA', payload: media })}
        setViewType={viewType => dispatch({ type: 'SET_VIEW_TYPE', payload: viewType })}
        setCurrentPage={page => dispatch({ type: 'SET_CURRENT_PAGE', payload: page })}
        setNews={news => dispatch({ type: 'SET_NEWS', payload: news })}
        setSubNews={subNews => dispatch({ type: 'SET_SUB_NEWS', payload: subNews })}      
        />
      <PressContent
        media={state.media}
        viewType={state.viewType} 
        news={state.news}
        subNews={state.subNews}
        currentPage={state.currentPage}
        setCurrentPage={page => dispatch({ type: 'SET_CURRENT_PAGE', payload: page })}
      />
    </PressWrap>
  );
}
```
payload는 액션과 함께 전달되는 데이터
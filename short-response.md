# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**

`useEffect` is a React hook that allows you to perform side effects in functional components which are basically any actions that happen outside of React such as sending a fetch request or starting an animation. The `useEffect` react hook takes in two arguments, one being the callback function that performs the side effect logic after a component renders and a dependency array which controls when/if the side effect can run again.

useEffect(sideEffect) uses no dependency array and runs after every single render.

useEffect(sideEffect, []) contains an empty array and runs only once when the component mounts.

useEffect(sideEffect, [currentUser]) contains an array with a value in it and runs on mount and re-runs only when the currentUser value changes between renders.

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**

The code below throws an error because the `useEffect` hook expects its callback function to return either undefined or a cleanup function which is a function used to clean up side effects before the effect re-runs or before the component unmounts. An async function automatically returns a promise and React will try to invoke that returned promise as if it were a cleanup function when unmounting or re-running which causes a runtime error. To fix this you would need to define the async function inside the effect callback and call it immediately.

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**

The **refetch-after-write** pattern involves triggering a request to fetch data from the server immediately after using a CRUD method resource rather than manually updating state in the UI. We have to re-fetch because it ensures that you've received the latest server state including updates made by other users.

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**

(a) Without a proxy requests like `fetch('/api/entries')` are resolved against the current page's origin: http://localhost:5173/api/entries.

(b) The Vite dev server proxy intercepts requests made to the dev server matching a prefix (like /api) and forwards them behind the scenes to the backend origin (http://localhost:8080). This makes the browser view the request as same-origin, bypassing CORS restrictions during local development.

(c) In production, the compiled React frontend assets and Express API endpoints are typically served from the exact same server/origin, or requests are handled directly by a production reverse proxy (like Nginx), rendering the Vite development server proxy unnecessary.

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState("");
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>
        Clicked {count} times
      </button>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**

The bug in this code is that `useEffect` is missing a dependency array, this causes the hook to execute after every single render and when a user clicks the "clicked" button, the count updates which is what's causing that re-render that fires `useEffect` again and executes the logic even though query didn't change. To fix this, you would need to add query to a dependency array. Adding query as the dependency means that the effect runs once on mount and then re-runs specifically when query changes

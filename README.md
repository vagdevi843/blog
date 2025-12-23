import React, { useState, useEffect } from "react";
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate } from "react-router-dom";

/* -------------------- NAVBAR -------------------- */
function Navbar() {
  return (
    <nav style={styles.navbar}>
      <h2>📝 Blog App</h2>
      <div>
        <Link to="/" style={styles.link}>Home</Link>
        <Link to="/create" style={styles.link}>Create Post</Link>
      </div>
    </nav>
  );
}

/* -------------------- HOME PAGE -------------------- */
function Home({ posts }) {
  return (
    <div style={styles.container}>
      <h2>All Blog Posts</h2>

      {posts.length === 0 && <p>No posts available</p>}

      {posts.map((post, index) => (
        <div key={index} style={styles.card}>
          <h3>{post.title}</h3>
          <p><b>Author:</b> {post.author}</p>
          <p>{post.content.slice(0, 100)}...</p>
          <Link to={`/post/${index}`}>Read More</Link>
        </div>
      ))}
    </div>
  );
}

/* -------------------- CREATE POST -------------------- */
function CreatePost({ posts, setPosts }) {
  const [title, setTitle] = useState("");
  const [author, setAuthor] = useState("");
  const [content, setContent] = useState("");
  const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();

    const newPost = { title, author, content };
    setPosts([...posts, newPost]);

    navigate("/");
  };

  return (
    <div style={styles.container}>
      <h2>Create Blog Post</h2>

      <form onSubmit={handleSubmit} style={styles.form}>
        <input
          type="text"
          placeholder="Title"
          required
          onChange={(e) => setTitle(e.target.value)}
        />

        <input
          type="text"
          placeholder="Author Name"
          required
          onChange={(e) => setAuthor(e.target.value)}
        />

        <textarea
          placeholder="Content"
          rows="6"
          required
          onChange={(e) => setContent(e.target.value)}
        />

        <button type="submit">Add Post</button>
      </form>
    </div>
  );
}

/* -------------------- POST DETAIL -------------------- */
function PostDetail({ posts }) {
  const { id } = useParams();
  const post = posts[id];

  if (!post) return <p style={styles.container}>Post not found</p>;

  return (
    <div style={styles.container}>
      <h2>{post.title}</h2>
      <p><b>Author:</b> {post.author}</p>
      <p>{post.content}</p>
    </div>
  );
}

/* -------------------- MAIN APP -------------------- */
export default function App() {
  const [posts, setPosts] = useState([]);

  // Load from localStorage
  useEffect(() => {
    const savedPosts = JSON.parse(localStorage.getItem("posts"));
    if (savedPosts) setPosts(savedPosts);
  }, []);

  // Save to localStorage
  useEffect(() => {
    localStorage.setItem("posts", JSON.stringify(posts));
  }, [posts]);

  return (
    <BrowserRouter>
      <Navbar />
      <Routes>
        <Route path="/" element={<Home posts={posts} />} />
        <Route path="/create" element={<CreatePost posts={posts} setPosts={setPosts} />} />
        <Route path="/post/:id" element={<PostDetail posts={posts} />} />
      </Routes>
    </BrowserRouter>
  );
}

/* -------------------- STYLES -------------------- */
const styles = {
  navbar: {
    background: "#4f46e5",
    color: "white",
    padding: "15px",
    display: "flex",
    justifyContent: "space-between",
    alignItems: "center"
  },
  link: {
    color: "white",
    marginLeft: "15px",
    textDecoration: "none"
  },
  container: {
    padding: "20px",
    maxWidth: "800px",
    margin: "auto"
  },
  card: {
    background: "#fff",
    padding: "15px",
    marginBottom: "15px",
    borderRadius: "8px",
    boxShadow: "0 2px 6px rgba(0,0,0,0.1)"
  },
  form: {
    display: "flex",
    flexDirection: "column",
    gap: "10px"
  }
};


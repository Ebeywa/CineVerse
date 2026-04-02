// CineVerse - Starter Full Stack (Frontend focus with mock backend) // Tech: React + Tailwind + simple mock API

import { useState, useEffect } from "react";

// Mock Data const movies = [ { id: 1, title: "Inception", genre: "Sci-Fi", year: 2010, duration: "2h 28m", rating: 8.8, thumbnail: "https://via.placeholder.com/300x180", videoUrl: "https://www.w3schools.com/html/mov_bbb.mp4", }, { id: 2, title: "The Dark Knight", genre: "Action", year: 2008, duration: "2h 32m", rating: 9.0, thumbnail: "https://via.placeholder.com/300x180", videoUrl: "https://www.w3schools.com/html/movie.mp4", }, ];

function VideoPlayer({ video }) { return ( <div className="w-full"> <video
src={video.videoUrl}
controls
className="w-full rounded-2xl shadow-lg"
/> <h2 className="text-xl mt-2 font-semibold">{video.title}</h2> <p className="text-gray-400 text-sm"> {video.year} • {video.duration} • ⭐ {video.rating} </p> </div> ); }

function MovieCard({ movie, onClick }) { return ( <div onClick={() => onClick(movie)} className="cursor-pointer hover:scale-105 transition" > <img
src={movie.thumbnail}
alt={movie.title}
className="rounded-xl"
/> <h3 className="mt-2 font-medium">{movie.title}</h3> </div> ); }

function Home({ onSelect }) { return ( <div className="grid grid-cols-2 md:grid-cols-4 gap-4"> {movies.map((m) => ( <MovieCard key={m.id} movie={m} onClick={onSelect} /> ))} </div> ); }

function Search({ onSelect }) { const [query, setQuery] = useState(""); const [results, setResults] = useState(movies);

useEffect(() => { setResults( movies.filter((m) => m.title.toLowerCase().includes(query.toLowerCase()) ) ); }, [query]);

return ( <div> <input type="text" placeholder="Search movies..." className="w-full p-2 rounded mb-4 bg-gray-800" value={query} onChange={(e) => setQuery(e.target.value)} /> <div className="grid grid-cols-2 md:grid-cols-4 gap-4"> {results.map((m) => ( <MovieCard key={m.id} movie={m} onClick={onSelect} /> ))} </div> </div> ); }

export default function App() { const [selected, setSelected] = useState(null); const [tab, setTab] = useState("home");

return ( <div className="bg-black text-white min-h-screen p-4"> <header className="text-2xl font-bold mb-4">🎬 YouTube Movies</header>

{selected ? (
    <VideoPlayer video={selected} />
  ) : tab === "home" ? (
    <Home onSelect={setSelected} />

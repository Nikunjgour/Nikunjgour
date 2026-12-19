![Nikunj Gour — Full-stack developer](./assets/profile.svg)

I’m a computer science student building web apps with React, Node.js and MongoDB. I like working on both sides of a feature, from the first click in the browser to the data stored behind it.

Lately I’ve been building **DocMind**, where you can ask a question about a PDF and check the exact passage behind the answer.

**Open to internships and full-time developer roles** · [Connect on LinkedIn ↗](https://www.linkedin.com/in/nikunj-gour-84589037b/)

## Selected projects

| Project | What you can do | Built with |
| :--- | :--- | :--- |
| [**DocMind RAG**](https://github.com/Nikunjgour/Docmind-RAG) | Ask questions about PDFs and text files, watch answers stream in and inspect page citations. | React, Express, Gemini, Atlas Vector Search |
| [**ShaadiPage**](https://github.com/Nikunjgour/Sadhipage) · [Live demo ↗](https://sadhipage.vercel.app/) | Turn wedding details into a website, collect RSVPs and track guest responses. | React, Node.js, MongoDB, Gemini |
| [**SkyBook**](https://github.com/Nikunjgour/skybook) · [Live demo ↗](https://skybook-two.vercel.app/) | Search flights, check seat availability by date and manage bookings. | Next.js, TypeScript, Tailwind CSS, MongoDB |
| [**MagicPages**](https://github.com/Nikunjgour/MAGIC_PAGES) | Turn a photo and a story template into a personalized, printable coloring page. | React, Express, MongoDB, Cloudinary |

## Tools I use

**Frontend** · JavaScript, TypeScript, React, Next.js, Tailwind CSS  
**Backend** · Node.js, Express, REST APIs, JWT, bcrypt  
**Data & tooling** · MongoDB, Mongoose, Git, Docker, Postman

## How I test my work

For DocMind, I wrote a [retrieval benchmark](https://github.com/Nikunjgour/Docmind-RAG/tree/main/backend/eval) to check whether the right page comes back and whether the app declines unrelated questions. On a small sample handbook, one unrelated question slipped through. After tuning the similarity cutoff and the refusal prompt, the app declined all five on the rerun.

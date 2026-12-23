# Tom's Christmas Tree

A personalized, camera-free icy-blue and silver Christmas tree based on the original open-source project.

## Features
- No webcam permission or hand tracking required.
- Mouse drag rotates the scene; mouse wheel zooms.
- Opens with the tree already assembled.
- Click **SCATTER THE MEMORIES** to disperse the ornaments; click again to reassemble.
- Custom greeting: “Merry Christmas, Tom!”
- Photo star uses `public/photos/top.jpg`.
- Tree ornaments use `public/photos/1.jpg` through `public/photos/9.jpg`.

## Run locally
Requires Node.js 18+.

```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Deploy
Upload this project to a GitHub repository and import it into Vercel or Netlify. Set the build command to `npm run build` and output directory to `dist`.

## Photo credits
- `top.jpg` and `1.jpg`: supplied by the user.
- `2.jpg`–`9.jpg`: original winter holiday illustrations created for this personalized version.

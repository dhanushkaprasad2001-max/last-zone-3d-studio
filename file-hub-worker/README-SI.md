# LAST ZONE FILE HUB — Cloudflare R2 API

මෙය File Hub එකේ private upload API එකයි. Frontend එක GitHub Pages හි `/file-hub/` ලෙස host වේ.

## Cloudflare එකේ එක් වරක් සකස් කරන්න

1. Cloudflare Dashboard → R2 Object Storage → Create bucket → නම `last-zone-file-hub`.
2. Workers & Pages → Create → Worker. මේ repository එකේ `file-hub-worker` folder එක deploy කරන්න (Wrangler project).
3. Worker Settings → Bindings → R2 bucket binding එකක් එක් කරන්න: Variable name `FILES`, bucket `last-zone-file-hub`.
4. Worker Settings → Variables and Secrets → Secrets දෙකක් එක් කරන්න:
   - `HUB_PASSWORD`: ඔයාගේම දිගු, අනුමාන කළ නොහැකි password එක.
   - `SIGNING_SECRET`: වෙනම දිගු random secret එකක් (අවම වශයෙන් අක්ෂර 40ක්).
5. Worker URL එක copy කර File Hub එකේ API address field එකට දාන්න.

## Deploy with Wrangler (PC)

```bash
cd file-hub-worker
npm install -g wrangler
wrangler login
wrangler secret put HUB_PASSWORD
wrangler secret put SIGNING_SECRET
wrangler deploy
```

## Security

- R2 bucket එක public කරන්නේ නැහැ.
- Upload/list/delete සඳහා private password එක අවශ්‍යයි.
- Share links පැය 24කින් කල් ඉකුත් වේ.
- Service-role/API secrets browser code තුළ නොමැත.
- Share link එක තියෙන කෙනෙකුට එහි file/report එක කල් ඉකුත් වන තුරු විවෘත කළ හැක.

## Notes

- Upload එක 16 MB parts වලට බෙදා යවයි; විශාල file එකක් එක request එකකින් යැවීම අවශ්‍ය නැහැ.
- Browser එක GLB/FBX skeleton, meshes, materials, animations පරීක්ෂා කර report එකක් සාදයි.
- ZIP සඳහා file listing සහ text/code files වල මුල් කොටස report එකට ඇතුළත් කරයි.
- සියලුම file formats upload කළ හැක; preview/automatic inspection support එක format එක අනුව වෙනස් වේ.
- මේ source එක deploy කළ පසු Worker URL සහ R2 binding/secrets සකස් කරන තුරු uploads ක්‍රියා නොකරයි.

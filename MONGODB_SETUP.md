# Durable MongoDB storage on Vercel

The backend now fails closed on Vercel when MongoDB is unavailable. It will not report successful writes to the in-memory store or `/tmp`. Local development can still use the existing local fallback when `VERCEL` is not set.

## 1. Create the MongoDB Atlas database

1. Create or select a MongoDB Atlas project and cluster.
2. Create a database user dedicated to RK CONNEKT. Grant only the permissions needed for the application database, such as `readWrite` on `rk_connekt`.
3. Add the Vercel network access rule required by Atlas. Vercel functions use dynamic outbound IPs, so the usual deployment rule is `0.0.0.0/0` with a strong database password. If the account supports a private networking option, prefer that instead.
4. Copy the Atlas driver connection string. URL-encode any special characters in the database username or password.

Use a connection string shaped like:

```text
mongodb+srv://<user>:<url-encoded-password>@<cluster-host>/?retryWrites=true&w=majority
```

The backend selects the database using `MONGODB_DB`, so the URI does not need to contain a database name.

## 2. Set Vercel environment variables

In the Vercel project, add these variables for **Production**, and also for Preview if Preview deployments need the backend:

```text
MONGODB_URI=mongodb+srv://...
MONGODB_DB=rk_connekt
AUTH_SECRET=<long-random-secret>
UPSTREAM_API_URL=none
```

`VERCEL` is provided by Vercel automatically. Do not add the literal string `MONGODB_URI=` to the value; enter only the connection string.

Generate `AUTH_SECRET` locally with:

```bash
openssl rand -hex 32
```

Keep these values out of Git, `.env.example`, browser code, and logs. Changing `AUTH_SECRET` invalidates existing bearer tokens, which is expected after this hardening.

`UPSTREAM_API_URL=none` is recommended when MongoDB is the primary durable backend. The backend only uses the upstream proxy when MongoDB is not connected, so leaving the old Render URL configured can mask a MongoDB outage during reads.

## 3. Configure durable product-image storage with Cloudinary

Vercel must not persist product-image base64 data in MongoDB or `/tmp`. Create a Cloudinary account or use the existing project, then add these variables to the same Vercel environments as the backend:

```text
CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>
CLOUDINARY_FOLDER=rk-connekt/products
```

Use the Cloudinary API key, API secret, and cloud name from the Cloudinary Console. Store the API secret only in Vercel environment variables; do not commit it, expose it in frontend code, or paste it into logs. The `CLOUDINARY_URL` value must be entered as a single value without a `CLOUDINARY_URL=` prefix inside the value. URL-encode credentials if they contain characters that are reserved in a URI. Separate variables are also supported: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.

When an admin saves a product image, the backend uploads data-image content to Cloudinary and stores the resulting durable URL. On Vercel, if Cloudinary is not configured or an upload fails, the product write returns HTTP `503` with code `media/cloudinary-unavailable`; it does not store the base64 image in MongoDB. Local development retains its existing fallback behavior.

For products that were already stored with legacy base64 images, configure Cloudinary first and then call the authenticated admin migration endpoint:

```bash
curl -X POST https://<your-domain>/api/admin/migrate-photos \
  -H "Authorization: Bearer <admin-token>"
```

The response reports `uploadedPhotos` and `remainingLegacy`. Repeat or investigate failures until `remainingLegacy` is zero. Product image URLs should then reference Cloudinary rather than data URIs.

## 4. Deploy and verify

After saving the variables, redeploy the Vercel project. Check the health endpoint on the deployed domain:

```bash
curl -i https://<your-domain>/api/health
```

A healthy response includes:

```json
{
  "ok": true,
  "dbConnected": true,
  "mongodbConfigured": true,
  "mode": "mongodb",
  "durableStorage": true
}
```

If MongoDB is missing, unreachable, or rejected by Atlas, the backend now returns HTTP `503` with code `storage/mongodb-unavailable` rather than claiming that a registration, order, message, or admin write was saved.

## 5. Atlas and Cloudinary checklist

If health remains unavailable, verify:

- The Atlas database user is enabled and its password is URL-encoded.
- The cluster is running and the connection string uses the correct cluster host.
- Atlas Network Access allows Vercel egress, or private networking is configured.
- `MONGODB_DB` is exactly `rk_connekt`.
- Cloudinary API credentials and cloud name are valid, and `CLOUDINARY_FOLDER` is set as intended.
- Cloudinary variables were added to the same Vercel environment that was deployed.
- The deployment was restarted after changing variables.

No frontend changes are required for this setup.

# File Upload Guide: Secure & Efficient Assets

## Purpose
To provide a secure and scalable methodology for handling user uploads (images, documents, etc.), ensuring that the server isn't overloaded and malicious files are blocked.

## Core Principles
1. **Never Trust File Metadata**: Always validate the file size and magic numbers (not just the extension).
2. **Offload Storage**: Use cloud storage (AWS S3, Cloudinary, Firebase) for production. Never store files on the app server in production.
3. **Rename on Upload**: Use unique IDs (UUIDs) for filenames to prevent overwriting and directory traversal attacks.
4. **Asynchronous Processing**: Perform heavy tasks (e.g., resizing, virus scanning) in the background.

## Recommended Implementation (Multer + S3)

### 1. Configuration (Multer)
```typescript
const upload = multer({
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB limit
  fileFilter: (req, file, cb) => {
    if (file.mimetype.startsWith('image/')) cb(null, true);
    else cb(new Error('Only images are allowed'));
  }
});
```

### 2. Upload Logic (Service)
```typescript
export const uploadToS3 = async (file: Express.Multer.File) => {
  const fileName = `${uuid()}-${file.originalname}`;
  // AWS S3 upload logic here...
  return s3Url;
};
```

## Recommended Practices
- **Use Content Delivery Networks (CDN)**: Serve uploaded assets via CloudFront or similar.
- **Image Optimization**: Resize and compress images (using `sharp`) before storing.
- **Presigned URLs**: Use for secure, temporary access to private files.

## Common Mistakes
- **No Size Limit**: Allowing a user to upload a 2GB file and crashing the server memory.
- **Direct Local Storage**: Files disappearing when the server (e.g., Heroku, Docker) restarts.
- **Directory Traversal**: Using the user-provided filename directly: `path/to/uploads/${file.originalname}`.

## AI Assistant Instructions
- Automatically suggest using `Cloudinary` or `S3` for file storage.
- Include `sharp` for image-processing tasks by default.
- Always implement file size and type validation.

## Real-World Failure Cases
- **Failure**: A hacker uploads a `.php` file disguised as a `.jpg` and executes remote code on the server.
- **Fix**: Use a storage service that doesn't execute files and validate the true MIME type using a library that reads file headers.

## Best Practices Checklist
- [ ] File size limits enforced?
- [ ] Unique filenames generated?
- [ ] MIME type validated via magic numbers?

## Final Validation Checklist
- [ ] Are files stored in the cloud?
- [ ] Is there an image optimization pipeline?

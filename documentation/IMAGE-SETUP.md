# Image Setup & Management Guide

Guide to using placeholder images and optimizing images for the Compañía San Miguel website.

## 📋 Table of Contents

1. [Placeholder Images](#placeholder-images)
2. [Image Sizes](#image-sizes)
3. [Adding Images in Elementor](#adding-images-in-elementor)
4. [Image Optimization](#image-optimization)
5. [Responsive Images](#responsive-images)
6. [Alt Text Guidelines](#alt-text-guidelines)
7. [Replacing Placeholders](#replacing-placeholders)
8. [Troubleshooting](#troubleshooting)

## Placeholder Images

### What is Placekitten?

Placekitten is a placeholder service that generates random cat images for web development.

**Website:** https://placekitten.com/

**Features:**
- Free and unlimited
- Cute cat photos
- Customizable sizes
- Grayscale option
- No sign-up required

### URL Format

```
Basic: https://placekitten.com/WIDTH/HEIGHT

Examples:
https://placekitten.com/400/300    # 400px × 300px
https://placekitten.com/800/600    # 800px × 600px
https://placekitten.com/1200/800   # 1200px × 800px

Grayscale: https://placekitten.com/g/400/300
```

### Common Sizes

```
Mobile:     400×300, 300×300
Tablet:     600×400, 800×600
Desktop:    1200×800, 1000×600
Hero:       1920×600, 1600×500
Icon:       200×200, 150×150
Thumbnail:  300×300, 200×200
```

### Using in HTML

```html
<!-- Simple placeholder -->
<img src="https://placekitten.com/400/300" alt="Placeholder cat image">

<!-- Multiple sizes for different devices -->
<picture>
  <source media="(max-width: 640px)" srcset="https://placekitten.com/400/300">
  <source media="(max-width: 1024px)" srcset="https://placekitten.com/800/600">
  <img src="https://placekitten.com/1200/800" alt="Placeholder cat image">
</picture>
```

## Image Sizes

### Recommended Sizes by Section

#### Hero Section
```
Mobile:  400×300 or 600×400
Tablet:  800×600
Desktop: 1200×800 or 1920×600
```

Example: `https://placekitten.com/1920/600`

#### Service Cards
```
All sizes: 400×300
```

Example: `https://placekitten.com/400/300`

#### Gallery
```
Mobile:  300×300 (2 columns)
Tablet:  400×300 (3 columns)
Desktop: 300×300 (4+ columns)
```

Example: `https://placekitten.com/300/300`

#### About Section
```
Mobile:  300×400
Tablet:  400×600
Desktop: 500×600 or 400×500
```

Example: `https://placekitten.com/400/500`

#### Team Member
```
All sizes: 300×300 (square)
```

Example: `https://placekitten.com/300/300`

#### Blog Featured Image
```
Mobile:  400×250
Tablet:  600×400
Desktop: 800×500
```

Example: `https://placekitten.com/800/500`

## Adding Images in Elementor

### Step 1: Insert Image Element

1. Open page in Elementor
2. Click "+" to add element
3. Search "Image" or find in Basic section
4. Click "Image" element

### Step 2: Upload/Select Image

In right panel:
1. Click "Upload files" button
2. Choose image from computer
3. Or click "Media Library" to select existing

### Step 3: Set Image Size

In right panel → Content:

- **Size:** Thumbnail, Medium, Large, Full
- **Custom Size:** Set exact width/height
- **Aspect Ratio:** Square, 16:9, 4:3, etc.

### Step 4: Add Link (Optional)

In right panel → Content:
- **Link To:** Enable link
- **URL:** Enter destination URL

### Step 5: Style Image

In right panel → Style:
- **Border** - Add border
- **Border Radius** - Round corners
- **Box Shadow** - Add shadow
- **Opacity** - Make transparent
- **Hover Effect** - Animation on hover

### Using Placeholder URL

Instead of uploading, use Placekitten URL:

1. In Image element right panel
2. Click "Media Library"
3. Click "Insert image from URL"
4. Paste: `https://placekitten.com/400/300`
5. Click "Insert into page"

## Image Optimization

### Before Uploading

**Compress Images:**

1. **TinyPNG / TinyJPG**
   - Visit: https://tinypng.com/
   - Drag image to compress
   - Download compressed version

2. **ImageOptim** (Mac)
   - Free app
   - Drag images to optimize
   - Replaces with optimized version

3. **FileOptimizer** (Windows)
   - Free app
   - Batch process images
   - Lossless compression

### Image Formats

**Best Formats:**

- **JPG/JPEG** - Photos, complex images
- **PNG** - Graphics, transparent backgrounds
- **WebP** - Modern format, smaller file size
- **SVG** - Logos, icons, scalable

**Size Guidelines:**

```
Avatar/Icon:    <50KB
Thumbnail:      <100KB
Regular image:  <200KB
Hero/Banner:    <300KB
```

### WordPress Optimization Plugin

Install WP Smush:

1. Plugins → Add New
2. Search "WP Smush"
3. Install & Activate
4. Auto-compresses on upload
5. Bulk optimize existing images

## Responsive Images

### Using Picture Element

HTML5 `<picture>` for different images per device:

```html
<picture>
  <!-- Mobile -->
  <source media="(max-width: 640px)" 
          srcset="https://placekitten.com/400/300">
  
  <!-- Tablet -->
  <source media="(max-width: 1024px)" 
          srcset="https://placekitten.com/800/600">
  
  <!-- Desktop (fallback) -->
  <img src="https://placekitten.com/1200/800" 
       alt="Beautiful cat">
</picture>
```

### Using Srcset

Provide multiple resolutions:

```html
<img src="https://placekitten.com/400/300"
     srcset="https://placekitten.com/400/300 1x,
             https://placekitten.com/800/600 2x"
     alt="Cat image">
```

### In WordPress/Elementor

Elementor handles responsive automatically:

1. Upload image
2. Set size for each device (mobile/tablet/desktop)
3. Elementor generates responsive code
4. Image adapts to device

## Alt Text Guidelines

### Why Alt Text Matters

1. **Accessibility** - Screen readers describe images
2. **SEO** - Search engines index alt text
3. **User experience** - Shows if image fails to load

### How to Add Alt Text

**In WordPress:**

1. Media Library
2. Click image
3. Edit "Alt text" field
4. Save

**In Elementor:**

1. Select image element
2. Right panel → Content
3. Scroll to "Alt text"
4. Enter description

### Alt Text Examples

**BAD - Too vague:**
```
cat
image123
placeholder
```

**GOOD - Descriptive:**
```
Orange tabby cat sitting in sunny window
Group of business professionals in meeting
Colorful hand-knitted throw blanket on sofa
```

### Writing Good Alt Text

1. **Be descriptive** - What do you see?
2. **Be concise** - 100 characters or less
3. **Include context** - Where/what situation?
4. **Skip "image of"** - Assumed for img tags
5. **Describe purpose** - What's the image showing?

### Examples by Content Type

**Product Image:**
```
❌ Product photo
✅ Red leather shoulder bag with gold hardware
```

**Team Photo:**
```
❌ Our team
✅ Team portrait of six professionals in office
```

**Hero Image:**
```
❌ Banner
✅ Sunset over beach with palm trees
```

**Icon:**
```
❌ Icon
✅ Telephone icon for contact information
```

## Replacing Placeholders

### When You Have Real Images

1. **Export from current site**
2. **Download images locally**
3. **Optimize images**
4. **Upload to WordPress**
5. **Replace placeholders**

### Process

**Step 1: Download Real Images**

From Compañía San Miguel website:
1. Right-click image
2. "Save image as..."
3. Save to folder on computer

**Step 2: Optimize Images**

For each image:
1. Use TinyPNG/TinyJPG to compress
2. Resize to appropriate size
3. Save optimized version

**Step 3: Upload to WordPress**

1. Go to WordPress Admin
2. Media → Add New
3. Upload optimized images
4. Add title and alt text

**Step 4: Replace in Elementor**

1. Edit page in Elementor
2. Click placeholder image
3. Right panel → Change image
4. Select new image from Media Library
5. Update page

### Bulk Upload

Upload multiple images at once:

1. Media → Add New
2. Drag and drop multiple files
3. Add alt text for each
4. Use in pages

## Image Storage Structure

### Organization

```
wp-content/uploads/
├── 2026/
│   ├── 05/
│   │   ├── hero-image-1.jpg
│   │   ├── hero-image-2.jpg
│   │   ├── service-icons/
│   │   ├── gallery-images/
│   │   └── team-photos/
```

### Naming Convention

Use descriptive names:

```
❌ img_2024_05_10.jpg
❌ photo123.jpg

✅ hero-service-section.jpg
✅ team-photo-john-smith.jpg
✅ service-icon-consultation.png
```

## Image Performance Tips

### Lazy Loading

WordPress/Elementor automatic:
- Images load only when scrolled into view
- Reduces initial page load time
- Better mobile performance

### Image CDN

For faster delivery:
- Cloudflare
- BunnyCDN
- Amazon CloudFront
- Speeds up image delivery globally

### Caching

Install caching plugin:
- WP Super Cache
- WP Rocket
- WP Fastest Cache
- Caches images for repeat visitors

### Srcset & Sizes

Elementor automatically adds:
- Different image sizes for devices
- Proper `srcset` attributes
- Bandwidth optimization

## Common Image Sizes

### WordPress Media Library

After uploading, WordPress creates:

```
Thumbnail:    150×150px
Medium:       300×300px
Large:        1024×1024px
Full:         Original size
```

### Elementor Recommended

For best results, upload:
- Original: 1920-2400px width
- High quality (80-85% compression)
- Elementor generates all sizes

## Troubleshooting

### Image Not Showing

**Problem:** Placeholder shows broken image icon

**Solutions:**
1. Check image URL is correct
2. Check internet connection
3. Try different image size
4. Download and upload image to WordPress
5. Check browser cache (Ctrl+F5)

### Image Too Large/Small

**Problem:** Image doesn't fill area properly

**Solutions:**
1. Right-click image → Edit
2. Adjust width/height in right panel
3. Use "Fit" option to scale to container
4. Adjust column width if needed

### Image Pixelated

**Problem:** Image looks blurry or pixelated

**Solutions:**
1. Upload higher resolution image
2. Check actual image dimensions
3. Don't stretch small image to large area
4. Use WebP format for better quality

### Alt Text Not Saving

**Problem:** Alt text disappears after save

**Solutions:**
1. Make sure image element is selected
2. Check alt text field is visible
3. Try refreshing page
4. Clear browser cache
5. Try different browser

### Upload Limit

**Problem:** Can't upload image, file too large

**Solutions:**
1. Compress image with TinyPNG
2. Resize to smaller dimensions
3. Convert to JPG format
4. Contact hosting for limit increase

## Resources

- [Placekitten](https://placekitten.com/)
- [TinyPNG](https://tinypng.com/)
- [WordPress Image Guide](https://wordpress.org/support/article/media-library/)
- [Elementor Image Widget](https://elementor.com/help-center/widgets/image/)
- [Web Image Optimization](https://web.dev/image-optimization/)

---

**Created:** May 10, 2026  
**Last Updated:** May 10, 2026  
**Version:** 1.0.0

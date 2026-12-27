KAYLA PORTFOLIO — UPDATED PACKAGE

INSTALL
1. Back up your existing portfolio folder.
2. Replace index.html and style.css with the files in this package.
3. Keep config.js beside index.html. Your existing contact and project URLs are preserved.
4. Add images using the filenames listed below.
5. Preview with Live Server in VS Code.

PROFILE PHOTO
- assets/profile.jpg

PROJECT PREVIEW IMAGES
- assets/projects/ads-preview.jpg
- assets/projects/dmv-preview.jpg
- assets/projects/machine-learning-preview.jpg

EXPERIENCE SLIDER PHOTOS
Each experience gallery supports 3 photos by default. Missing files are ignored:
one valid image = one static photo; two or more = slider with arrows and dots.

ITS International Office:
- assets/experience/its-international-office-1.jpg
- assets/experience/its-international-office-2.jpg
- assets/experience/its-international-office-3.jpg

ILITS Data Management:
- assets/experience/ilits-data-management-1.jpg
- assets/experience/ilits-data-management-2.jpg
- assets/experience/ilits-data-management-3.jpg

180 Degrees Consulting ITS:
- assets/experience/180dc-its-1.jpg
- assets/experience/180dc-its-2.jpg
- assets/experience/180dc-its-3.jpg

Petrolida:
- assets/experience/petrolida-1.jpg
- assets/experience/petrolida-2.jpg
- assets/experience/petrolida-3.jpg

TO ADD MORE THAN 3 PHOTOS
In index.html, inside the relevant `gallery-track`, copy one `figure.gallery-slide`
block, paste it below the others, then change the image filename and alt text.
Continue the naming pattern with -4.jpg, -5.jpg, and so on. The slider reads all
gallery-slide items automatically.

TOEFL
In index.html, find `[Add score]` in the Additional section and replace it with
your actual score. Replace `[ITP / iBT]` with the test type you took.

SOCIAL LINKS
The LinkedIn and GitHub buttons read their URLs from config.js.

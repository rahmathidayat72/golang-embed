# golang-embed

![Go](https://img.shields.io/badge/Go-1.20-00ADD8?style=flat-square&logo=go&logoColor=white)

A small learning project that demonstrates Go's [`embed`](https://pkg.go.dev/embed) package, which bundles static files into the compiled binary.

## What it shows

| Technique | Code | Result |
|---|---|---|
| Embed one file as a `string` | `//go:embed files/text1.txt` | Prints the text file's content |
| Embed a binary file as `[]byte` | `//go:embed gambar.jpg` | Writes a copy of the image to `gambar-new.jpg` |
| Embed many files as `embed.FS` | `//go:embed files/*.txt` | Lists and prints every `.txt` file in `files/` |

## Run it

```bash
git clone https://github.com/rahmathidayat72/golang-embed.git
cd golang-embed
go run main.go
```

Because the files are embedded at build time, the compiled binary still works after the `files/` folder and the image are removed.

---

## 🇮🇩 Ringkasan

Proyek belajar untuk mendemonstrasikan package `embed` di Go: menyematkan satu file sebagai `string`, gambar sebagai `[]byte`, dan banyak file sekaligus sebagai `embed.FS`. Jalankan dengan `go run main.go`.

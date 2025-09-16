package main

import (
	"encoding/json"
	"fmt"
	"log"
	"math/rand"
	"net/http"
	"time"
)

var urlMap = make(map[string]string)

func generateShortID() string {
	const charset = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
	rand.Seed(time.Now().UnixNano())
	b := make([]byte, 6)
	for i := range b {
		b[i] = charset[rand.Intn(len(charset))]
	}
	return string(b)
}

func shortenHandler(w http.ResponseWriter, r *http.Request) {
	var data map[string]string
	_ = json.NewDecoder(r.Body).Decode(&data)
	original := data["url"]

	id := generateShortID()
	urlMap[id] = original

	shortURL := fmt.Sprintf("http://localhost:8080/%s", id)
	json.NewEncoder(w).Encode(map[string]string{"short_url": shortURL})
}

func redirectHandler(w http.ResponseWriter, r *http.Request) {
	id := r.URL.Path[1:]
	if original, ok := urlMap[id]; ok {
		http.Redirect(w, r, original, http.StatusFound)
	} else {
		http.NotFound(w, r)
	}
}

func main() {
	http.HandleFunc("/shorten", shortenHandler)
	http.HandleFunc("/", redirectHandler)

	fmt.Println("🔗 URL Shortener running at http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

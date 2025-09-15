package main

import (
	"encoding/json"
	"flag"
	"fmt"
	"net/http"
	"os"
)

type Meaning struct {
	PartOfSpeech string `json:"partOfSpeech"`
	Definitions  []struct {
		Definition string `json:"definition"`
		Example    string `json:"example"`
	} `json:"definitions"`
}

type Entry struct {
	Word     string    `json:"word"`
	Meanings []Meaning `json:"meanings"`
}

func lookup(word string) error {
	url := fmt.Sprintf("https://api.dictionaryapi.dev/api/v2/entries/en/%s", word)
	resp, err := http.Get(url)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != 200 {
		return fmt.Errorf("no entry found (status %d)", resp.StatusCode)
	}
	var entries []Entry
	if err := json.NewDecoder(resp.Body).Decode(&entries); err != nil {
		return err
	}
	for _, e := range entries {
		fmt.Printf("Word: %s\n", e.Word)
		for _, m := range e.Meanings {
			fmt.Printf(" %s\n", m.PartOfSpeech)
			for i, d := range m.Definitions {
				fmt.Printf("  %d. %s\n", i+1, d.Definition)
				if d.Example != "" {
					fmt.Printf("     e.g. %s\n", d.Example)
				}
			}
		}
	}
	return nil
}

func main() {
	word := flag.String("w", "", "word to lookup")
	flag.Parse()
	if *word == "" {
		fmt.Println("Usage: -w hello")
		os.Exit(1)
	}
	if err := lookup(*word); err != nil {
		fmt.Println("Error:", err)
	}
}

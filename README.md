# book-project-python
This project is a Book Recommendation Bot, a Python-based application designed to help users discover books based on their preferences.
import pandas as pd
import requests
import random
import os
import csv
import time
BOOKS_FILE = 'books_data.csv'
def fetch_and_save_books(genres):
    if os.path.exists(BOOKS_FILE):
        print(f"Data file '{BOOKS_FILE}' already exists. Skipping data collection.")
        return
    print("Fetching book data from Open Library API. This may take a moment...")
    api_url = "https://openlibrary.org/search.json"
    
    fieldnames = ['title', 'author', 'genre', 'publication_year', 'popularity', 'ranking']
    with open(BOOKS_FILE, 'w', newline='', encoding='utf-8') as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
        writer.writeheader()
        for genre in genres:
            try:
                params = {'subject': genre, 'limit': 100}
                response = requests.get(api_url, params=params, timeout=10)
                response.raise_for_status()  
                data = response.json()
                if 'docs' not in data:
                    print(f"Warning: No data found for genre '{genre}'.")
                    continue
                for doc in data['docs']:
                    title = doc.get('title', 'N/A')
                    author = ', '.join(doc.get('author_name', ['Unknown']))
                    publication_year = doc.get('first_publish_year', 'N/A')
                    popularity = doc.get('ratings_average', 0.0)
                    ranking = doc.get('ratings_count', 0)
                    writer.writerow({
                        'title': title,
                        'author': author,
                        'genre': genre,
                        'publication_year': publication_year,
                        'popularity': popularity,
                        'ranking': ranking
                    })
                print(f"Successfully fetched data for genre: {genre}")
                time.sleep(1) 
            except requests.exceptions.RequestException as e:
                print(f"Network error while fetching data for {genre}: {e}")
                os.remove(BOOKS_FILE) if os.path.exists(BOOKS_FILE) else None
                return
            except Exception as e:
                print(f"An unexpected error occurred: {e}")
                os.remove(BOOKS_FILE) if os.path.exists(BOOKS_FILE) else None
                return
    print(f"\nData collection complete. Data saved to '{BOOKS_FILE}'.")
def load_and_process_data():
    try:
        df = pd.read_csv(BOOKS_FILE)
        print(f"\nSuccessfully loaded {len(df)} books from '{BOOKS_FILE}'.")
        df.dropna(subset=['title', 'author', 'genre', 'publication_year'], inplace=True)
        df['publication_year'] = pd.to_numeric(df['publication_year'], errors='coerce', downcast='integer')
        df.dropna(subset=['publication_year'], inplace=True)
        df['popularity'] = df['popularity'].round(2)
        return df
    except FileNotFoundError:
        print(f"\nError: Data file '{BOOKS_FILE}' not found. Please run the script to fetch data first.")
        return None
    except pd.errors.EmptyDataError:
        print(f"\nError: Data file '{BOOKS_FILE}' is empty. Please check the file.")
        return None
    except Exception as e:
        print(f"An error occurred during data processing: {e}")
        return None
def filter_books(df):
    print("\n--- Filter Books ---")
    available_genres = df['genre'].unique()
    print("Available genres: " + ", ".join(available_genres))
    while True:
        genre = input("Enter a genre to filter by: ").lower().strip()
        if genre in available_genres:
            filtered_df = df[df['genre'] == genre]
            break
        else:
            print("Invalid genre. Please choose from the list above.")
    while True:
        try:
            min_popularity = float(input("Enter minimum popularity (e.g., 3.5): "))
            break
        except ValueError:
            print("Invalid input. Please enter a number.")
    while True:
        try:
            min_ranking = int(input("Enter minimum ranking (e.g., 50 for a popular book): "))
            break
        except ValueError:
            print("Invalid input. Please enter an integer.")
    while True:
        try:
            min_year = int(input("Enter earliest publication year (e.g., 1990): "))
            break
        except ValueError:
            print("Invalid input. Please enter an integer.")
    filtered_df = filtered_df[
        (filtered_df['popularity'] >= min_popularity) &
        (filtered_df['ranking'] >= min_ranking) &
        (filtered_df['publication_year'] >= min_year)
    ]
    if filtered_df.empty:
        print("\nNo books found matching your criteria.")
    else:
        print(f"\nFound {len(filtered_df)} books matching your criteria:")
        for index, row in filtered_df.head(10).iterrows():
            print(f"- {row['title']} by {row['author']} ({row['publication_year']}) - Pop: {row['popularity']:.2f}, Rank: {int(row['ranking'])}")
        if len(filtered_df) > 10:
            print("... and more. Displaying top 10 results.")
def suggest_random_book(df):
    print("\n--- Random Book Suggestion ---")
    available_genres = df['genre'].unique()
    print("Available genres: " + ", ".join(available_genres))
    while True:
        genre = input("Enter a genre to get a random suggestion: ").lower().strip()
        if genre in available_genres:
            break
        else:
            print("Invalid genre. Please choose from the list above.")
    filtered_df = df[df['genre'] == genre]
    if filtered_df.empty:
        print(f"No books found in the '{genre}' genre.")
    else:
        random_book = filtered_df.sample(n=1).iloc[0]
        print("\nHere is a random book suggestion for you:")
        print(f"  Title: {random_book['title']}")
        print(f"  Author: {random_book['author']}")
        print(f"  Genre: {random_book['genre']}")
        print(f"  Publication Year: {int(random_book['publication_year'])}")
        print(f"  Popularity: {random_book['popularity']:.2f} (out of 5)")
        print(f"  Ranking: {int(random_book['ranking'])} reviews")
def main():
    genres_to_collect = ['fantasy', 'science fiction', 'mystery', 'thriller', 'romance']
    fetch_and_save_books(genres_to_collect)
    book_df = load_and_process_data()
    if book_df is None:
        return
    print("\nWelcome to the Book Recommendation Bot!")
    while True:
        print("\nWhat would you like to do?")
        print("1. Filter books")
        print("2. Get a random book suggestion")
        print("3. Exit")
        choice = input("Enter your choice (1-3): ")
        if choice == '1':
            filter_books(book_df)
        elif choice == '2':
            suggest_random_book(book_df)
        elif choice == '3':
            print("Thank you for using the BookBot!")
            break
        else:
            print("Invalid choice. Please enter 1, 2, or 3.")
if __name__ == "__main__":
    main()

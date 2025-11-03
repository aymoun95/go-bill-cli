# Golang Bill Manager

This repository is a simple bill management application written in Go. It demonstrates basic Go concepts such as structs, methods, file I/O, and formatting output.

## Features

- Create new bills with a name
- Add items and their prices to a bill
- Add a tip to the bill
- Format and display the bill breakdown
- Save the bill to a text file in the `bills/` directory

## File Structure

- `main.go`: Entry point for the application (not shown here)
- `bill.go`: Contains the `bill` struct and related methods for bill management
- `bills/`: Directory where saved bill text files are stored (e.g., `luigi bill.txt`)

## Example Bill File

```
Bill breakdown:
pie:                      ...$4.55
cake:                     ...$5.99
tip:                      ...$2.00
total:                    ...$12.54
```

## Usage

1. Clone the repository:
   ```sh
   git clone <repo-url>
   cd golang
   ```
2. Run the application:
   ```sh
   go run main.go
   ```
3. Follow the prompts to create and manage bills.

## Requirements

- Go 1.18 or higher

## License

MIT

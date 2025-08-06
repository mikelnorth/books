# Audiobook Organizer for Audiobookshelf

A comprehensive Python tool to organize disorganized audiobook collections into a structured format suitable for Audiobookshelf.

## Features

- **Automatic Metadata Extraction**: Parses author, title, and series information from folder names
- **Multiple Naming Pattern Support**: Handles various common audiobook naming conventions
- **Online Metadata Lookup**: Searches Open Library API for missing author information
- **Series Detection**: Automatically identifies and organizes series books
- **Multi-disc Support**: Handles audiobooks split across multiple discs/folders
- **Safe File Operations**: Includes dry-run mode and comprehensive error handling
- **Comprehensive Reporting**: Generates detailed reports of the organization process

## Supported Naming Patterns

The tool recognizes the following folder naming patterns:

1. **Series with Number**: `Author - Series.Number - Title`

   - Example: `Catherine Coulter - FBI.18 - Nemesis`

2. **Series in Parentheses**: `Author - (Series Number) Title`

   - Example: `Clive Cussler - (Dirk Pitt 13) Shock Wave`

3. **Year Format**: `Author - Year - Title`

   - Example: `Adam Savage - 2019 - Every Tool's a Hammer`

4. **Simple Author-Title**: `Author - Title`

   - Example: `Barry J Hutchison - Space Team`

5. **Title Only**: `Title` (will attempt to find author online)
   - Example: `The Gift of Failure`

## Installation

1. **Clone or download the script**:

   ```bash
   # If you have git
   git clone <repository-url>
   cd audiobook-organizer

   # Or download the files directly
   ```

2. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

3. **Make the script executable** (optional):
   ```bash
   chmod +x audiobook_organizer.py
   ```

## Usage

### Basic Usage

```bash
python audiobook_organizer.py /path/to/your/audiobooks
```

This will organize all audiobooks in the specified directory into a new `organized_audiobooks` folder.

### Advanced Usage

```bash
# Specify custom output directory
python audiobook_organizer.py /path/to/audiobooks --output-dir /path/to/organized

# Dry run mode (see what would be done without moving files)
python audiobook_organizer.py /path/to/audiobooks --dry-run

# Combine options
python audiobook_organizer.py /path/to/audiobooks --output-dir /path/to/organized --dry-run
```

### Command Line Options

- `source_dir`: Path to the directory containing your audiobooks (required)
- `--output-dir`: Output directory for organized audiobooks (default: `organized_audiobooks`)
- `--dry-run`: Show what would be done without actually moving files

## Output Structure

The tool creates the following directory structure:

```
organized_audiobooks/
├── Author Name/
│   ├── Book Title/
│   │   ├── Author Name - Book Title.mp3
│   │   ├── cover.jpg
│   │   └── info.txt
│   └── Series Name/
│       ├── Book Title #1/
│       │   ├── Author Name - Series Name - Book Title #1.mp3
│       │   └── ...
│       └── Book Title #2/
│           ├── Author Name - Series Name - Book Title #2.mp3
│           └── ...
└── To Be Reviewed/
    ├── Unrecognized Folder 1/
    └── Unrecognized Folder 2/
```

## File Naming

### Single File Audiobooks

- **Input**: `Author - Title.mp3`
- **Output**: `Author - Title.mp3`

### Multi-part Audiobooks

- **Input**: Multiple files in a folder
- **Output**: `Author - Title - Part 01.mp3`, `Author - Title - Part 02.mp3`, etc.

### Series Books

- **Input**: `Author - Series.Number - Title.mp3`
- **Output**: `Author - Series Name - Title #Number.mp3`

## Supported Audio Formats

- MP3 (`.mp3`)
- M4A (`.m4a`)
- M4B (`.m4b`)
- FLAC (`.flac`)
- WAV (`.wav`)
- AAC (`.aac`)

## Examples

### Example 1: Simple Organization

```bash
# Before running the script
/path/to/audiobooks/
├── Catherine Coulter - FBI.18 - Power Play/
├── Clive Cussler - (Dirk Pitt 13) Shock Wave/
└── Adam Savage - 2019 - Every Tool's a Hammer/

# After running the script
organized_audiobooks/
├── Catherine Coulter/
│   └── FBI/
│       └── Power Play/
│           ├── Catherine Coulter - FBI - Power Play #18.mp3
│           └── cover.jpg
├── Clive Cussler/
│   └── Dirk Pitt/
│       └── Shock Wave/
│           ├── Clive Cussler - Dirk Pitt - Shock Wave #13.mp3
│           └── ...
└── Adam Savage/
    └── Every Tool's a Hammer/
        └── Adam Savage - Every Tool's a Hammer.mp3
```

### Example 2: Dry Run Mode

```bash
python audiobook_organizer.py /path/to/audiobooks --dry-run
```

Output:

```
2024-01-15 10:30:00 - INFO - DRY RUN MODE - No files will be moved
2024-01-15 10:30:01 - INFO - Would process: Catherine Coulter - FBI.18 - Power Play -> BookMetadata(author='Catherine Coulter', title='Power Play', series='FBI', series_number=18, ...)
2024-01-15 10:30:02 - INFO - Would process: Clive Cussler - (Dirk Pitt 13) Shock Wave -> BookMetadata(author='Clive Cussler', title='Shock Wave', series='Dirk Pitt', series_number=13, ...)
```

## Error Handling

The tool includes comprehensive error handling:

1. **Unrecognized Patterns**: Folders that don't match any known pattern are moved to `To Be Reviewed/`
2. **Missing Audio Files**: Folders without audio files are reported in the log
3. **Network Issues**: Online metadata lookup failures are logged but don't stop processing
4. **File System Errors**: Permission issues and other file system problems are caught and reported

## Reports

After processing, the tool generates a detailed report at `organized_audiobooks/organization_report.txt` containing:

- Total books processed
- Failed books
- Books moved to review
- List of successfully organized books
- Output directory locations

## Safety Features

1. **Dry Run Mode**: Test the tool without making any changes
2. **Backup Recommendation**: Always backup your audiobook collection before running
3. **Incremental Processing**: Can be run multiple times safely
4. **Error Recovery**: Failed operations don't affect successfully processed books

## Troubleshooting

### Common Issues

1. **"No audio files found"**: Check that the folder contains supported audio formats
2. **"Moved to review"**: The folder name doesn't match any known pattern
3. **Permission errors**: Ensure you have read/write permissions for the directories

### Getting Help

1. Run with `--dry-run` first to see what would be processed
2. Check the generated report for details about any issues
3. Review the `To Be Reviewed` folder for unrecognized patterns

## Contributing

To add support for new naming patterns:

1. Add the pattern to the `extract_metadata_from_path` method
2. Update the documentation with examples
3. Test with sample data

## License

This tool is provided as-is for personal use. Please ensure you have the right to organize your audiobook collection.

## Disclaimer

This tool moves and renames files. Always backup your audiobook collection before running this tool. The authors are not responsible for any data loss.
# books

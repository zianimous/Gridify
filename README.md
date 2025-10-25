# Gridify

**Gridify** is a CakePHP 5 plugin to easily create dynamic, AJAX-powered data tables with a modern UI/UX.  
It supports features like checkboxes, action buttons, filtering, and foreign key mapping.  

---

## Features

- Automatic table generation from your database columns
- AJAX loading for performance
- Checkbox selection for bulk actions
- Edit, View, Delete action buttons
- Customizable filters via modal
- Handles foreign key relationships
- Supports CakePHP 5
- Easy to integrate and reusable across projects

---

## Installation

### 1. Using Composer (recommended)

Add repository locally (if developing locally):

```json
"repositories": [
    {
        "type": "path",
        "url": "plugins/Gridify",
        "options": {
            "symlink": true
        }
    }
]
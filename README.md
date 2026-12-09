# Drag & Drop UI Builder

A simple React-based drag-and-drop UI builder that allows users to create layouts by adding and positioning elements on a canvas.

## Features & Application

✨ **Easy Element Creation**
- Add buttons, text, or container divs to the canvas with one click

🎯 **Intuitive Dragging**
- Drag elements around the canvas to position them exactly where you want
- Elements stay within canvas bounds

🎨 **Element Customizations**
- Edit text for buttons and text elements
- Change background color for any element
- View element position information

🔄 **Real-time State Management**
- All elements stored in React state.
- Dynamic rendering from state changes

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The app will start on `http://localhost:5173`

### Build for Production

```bash
npm run build
```

## How to Use

1. **Add Elements**: Click one of the buttons in the toolbar to add a Button, Text, or Container to the canvas
2. **Move Elements**: Click and drag any element on the canvas to reposition it
3. **Edit Properties**: Click an element to select it, then use the Properties panel on the right to:
   - Change text (for buttons and text elements)
   - Change background color using the color picker
4. **Delete Elements**: Select an element and click "Delete Element" in the Properties panel

## Project structure

```
src/
├── App.jsx          # Main application component
├── main.jsx         # React entry point
└── index.css        # Global styles
```

## Technologies Used

- **React 18** - UI library with hooks
- **Vite** - Build tool and dev server
- **CSS-in-JS** - Inline styles for simplicity

## Notes

- The application uses only basic React hooks (useState) - no complex state management libraries
- All styling is done with inline CSS for simplicity
- The entire application logic is contained in a single `App.jsx` file for beginner-friendliness

## License

MIT
#include <stdio.h>

int main() {
    int pid[20], at[20], bt[20], ct[20], tat[20], wt[20];
    int n, i, j, temp;
    int current_time = 0;
    float total_tat = 0, total_wt = 0;

    printf("Enter the total number of processes: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++) {
        pid[i] = i + 1;
        printf("\nFor Process P%d:\n", pid[i]);
        printf("  Enter Arrival Time (AT): ");
        scanf("%d", &at[i]);
        printf("  Enter Burst Time (BT)  : ");
        scanf("%d", &bt[i]);
    }

    for (i = 0; i < n - 1; i++) {
        for (j = 0; j < n - i - 1; j++) {
            if (at[j] > at[j + 1]) {
                temp = at[j];
                at[j] = at[j + 1];
                at[j + 1] = temp;

                temp = bt[j];
                bt[j] = bt[j + 1];
                bt[j + 1] = temp;

                temp = pid[j];
                pid[j] = pid[j + 1];
                pid[j + 1] = temp;
            }
        }
    }

    for (i = 0; i < n; i++) {
        if (current_time < at[i]) {
            current_time = at[i];
        }

        ct[i] = current_time + bt[i];
        current_time = ct[i];

        tat[i] = ct[i] - at[i];
        wt[i] = tat[i] - bt[i];

        total_tat = total_tat + tat[i];
        total_wt = total_wt + wt[i];
    }

    printf("\nProcess\tAT\tBT\tCT\tTAT\tWT\n");
    printf("--------------------------------------------\n");
    for (i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n", 
               pid[i], at[i], bt[i], ct[i], tat[i], wt[i]);
    }

    printf("\nAverage Turnaround Time = %.2f", total_tat / n);
    printf("\nAverage Waiting Time    = %.2f\n", total_wt / n);

    return 0;
}

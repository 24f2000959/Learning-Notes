```css
{

    /* 1. Positioning */
    position: relative;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 10;
    float: none;
    clear: both;

    /* 2. Display & Layout */
    display: flex;
    flex-direction: column;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    align-content: center;
    gap: 10px;
    order: 1;
    flex: 1;
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: auto;

    /* 3. Box Model - Dimensions */
    width: 100%;
    min-width: 200px;
    max-width: 1200px;
    height: auto;
    min-height: 100px;
    max-height: 500px;

    /* 4. Box Model - Spacing */
    margin: 10px;
    margin-top: 5px;
    padding: 20px;

    /* 5. Border */
    border: 2px solid black;
    border-width: 2px;
    border-style: solid;
    border-color: black;
    border-radius: 10px;

    /* 6. Background */
    background: linear-gradient(
        135deg,
        #064E50,
        #0D9488
    );
    background-color: #064E50;
    background-image: none;
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;

    /* 7. Typography */
    color: white;
    font-family: Arial, sans-serif;
    font-size: 16px;
    font-weight: 500;
    font-style: normal;
    line-height: 1.5;
    letter-spacing: 1px;
    word-spacing: 2px;
    text-align: center;
    text-decoration: none;
    text-transform: none;
    text-shadow: none;
    white-space: normal;
    overflow-wrap: break-word;

    /* 8. Overflow */
    overflow: auto;
    overflow-x: hidden;
    overflow-y: auto;

    /* 9. Visibility */
    visibility: visible;
    opacity: 1;

    /* 10. Effects */
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
    filter: none;
    cursor: pointer;

    /* 11. Transform */
    transform: none;
    transform-origin: center;

    /* 12. Transition */
    transition: all 0.3s ease;

    /* 13. Animation */
    animation: none;

    /* 14. Interaction */
    pointer-events: auto;
    user-select: none;

}
```

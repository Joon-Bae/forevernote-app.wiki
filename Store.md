store = {
    session: {},
    notebooks: {
        // need to set up default notebook. 
        notebookId: {
            ...notebookData,
            notes: {...normalizedNotes}
        },
        optionalOrderedList: []
    }
}
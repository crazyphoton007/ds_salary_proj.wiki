<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Special Study Documentation Form</title>
</head>
<body>
    <h1>Special Study Documentation Form</h1>
    <form action="/submit_form" method="post">
        Special Study #: <input type="text" name="special_study_number" required><br>
        Number of Plates: <input type="number" name="number_of_plates" required><br>
        Sample ID Range: <input type="text" name="sample_id_range" required><br>
        Goal of Study: <input type="text" name="goal_of_study" required><br>
        User (Dropped): <input type="text" name="user_dropped"><br>
        Date (Dropped): <input type="date" name="date_dropped"><br>
        User (Transferred): <input type="text" name="user_transferred"><br>
        Date (Transferred): <input type="date" name="date_transferred"><br>
        New Sample ID Range (if separated): <input type="text" name="new_sample_id_range"><br>
        SOP Utilized: <input type="text" name="sop_utilized"><br>
        Extraction Buffer Lot #: <input type="text" name="extraction_buffer_lot"><br>
        Dilution Buffer Lot #: <input type="text" name="dilution_buffer_lot"><br>
        Liquid Transfer Machine ID: <input type="text" name="liquid_transfer_machine_id"><br>
        Any changes to procedure: <textarea name="changes_to_procedure"></textarea><br>
        Date of Drop Off: <input type="date" name="date_of_drop_off" required><br>
        Drop Off Location: <input type="text" name="drop_off_location" required><br>
        <button type="submit">Submit Form</button>
    </form>
</body>
</html>

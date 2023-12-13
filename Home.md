<!DOCTYPE html>
<html>
<head>
    <title>Special Study Documentation Form</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .form-title { font-weight: bold; text-align: center; margin-bottom: 20px; }
        .section-header { font-style: italic; margin-top: 20px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], textarea { width: 100%; }
        .input-field { border: none; border-bottom: 1px solid #000; margin-bottom: 15px; }
        .container { margin: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <div class="form-title">Special Study Documentation Form</div>
        
        <div class="section-header">Trait Purity Special Studies only</div>

        <label>Special Study #:</label>
        <input type="text" class="input-field" name="special_study_number" placeholder="Enter Study #">

        <label>Number of Plates:</label>
        <input type="text" class="input-field" name="number_of_plates" placeholder="Enter Number of Plates">

        <label>Sample ID Range:</label>
        <input type="text" class="input-field" name="sample_id_range" placeholder="Enter Sample ID Range">

        <label>Goal of Study:</label>
        <textarea name="goal_of_study" rows="4" class="input-field" placeholder="Enter Goal of Study"></textarea>

        <div class="section-header">SAMPLE MANAGEMENT PERSONNEL ONLY ABOVE THIS LINE</div>

        <label>In the event of sample split ONLY, new Sample ID Range:</label>
        <input type="text" class="input-field" name="new_sample_id_range_split" placeholder="Enter New Sample ID Range">

        <label>User (Dropped):</label>
        <input type="text" class="input-field" name="user_dropped" placeholder="Enter User (Dropped)">

        <label>Date (Dropped):</label>
        <input type="text" class="input-field" name="date_dropped" placeholder="Enter Date (Dropped)">

        <label>User (Transferred):</label>
        <input type="text" class="input-field" name="user_transferred" placeholder="Enter User (Transferred)">

        <label>Date (Transferred):</label>
        <input type="text" class="input-field" name="date_transferred" placeholder="Enter Date (Transferred)">

        <label>In the event of sample separation ONLY, new Sample ID Range:</label>
        <input type="text" class="input-field" name="new_sample_id_range_separation" placeholder="Enter New Sample ID Range for Separation">

        <label>Standard Operating Procedure utilized:</label>
        <input type="text" class="input-field" name="standard_operating_procedure" placeholder="Enter SOP Used">

        <label>Standard Lot #:</label>
        <input type="text" class="input-field" name="standard_lot_number" placeholder="Enter Standard Lot #">

        <label>Extraction Buffer:</label>
        <input type="text" class="input-field" name="extraction_buffer" placeholder="Enter Extraction Buffer">

        <label>Dilution Buffer:</label>
        <input type="text" class="input-field" name="dilution_buffer" placeholder="Enter Dilution Buffer">

        <label>Liquid transfer machine identification number:</label>
        <input type="text" class="input-field" name="liquid_transfer_machine_id" placeholder="Enter Machine ID">

        <label>Any changes to procedure:</label>
        <textarea name="changes_to_procedure" rows="4" class="input-field" placeholder="Describe any changes to procedure"></textarea>

        <label>Date of Drop Off:</label>
        <input type="text" class="input-field" name="date_of_drop_off" placeholder="Enter Date of Drop Off">

        <label>Drop Off Location:</label>
        <input type="text" class="input-field" name="drop_off_location" placeholder="Enter Drop Off Location">

        <label>Version:</label>
        <input type="text" class="input-field" name="version" value="1.0" readonly>
    </div>
</body>
</html>

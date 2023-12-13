from flask import Flask, request, render_template, redirect, url_for
import csv
import os

app = Flask(__name__)


mandatory_fields = ['represent_set', 'type', 'special_study_no.', 'special_Study', 'No_of_plates', 
                    'Id_Range', 'Goal_Study', 'new_Id_range', 'user_dropped', 'date_dropped', 
                    'user_transferred', 'date_transferred', 'seperation_Id', 'operating_procedure_utilized', 
                    'standard_lot', 'Extraction_Buffer', 'ext_lot', 'Dilution_Buffer', 'dil_lot', 
                    'machine_identification_number', 'any_Procedure_change', 'date_drop_off', 'drop_off_location']


@app.route('/', methods=['GET', 'POST'])
def form():
    if request.method == 'POST':
        
        for field in mandatory_fields:
            if not request.form.get(field):
                
                return f'Error: {field} is required', 400

        
        if not os.path.exists('data.csv'):
            with open('data.csv', 'w', newline='') as file:
                writer = csv.writer(file)
                writer.writerow(mandatory_fields)

        with open('data.csv', 'a', newline='') as file:
            writer = csv.writer(file)
            writer.writerow([request.form.get(field) for field in mandatory_fields])

        
        return redirect(url_for('form'))
    return render_template('form.html')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5006, debug=True)



88888888

<!DOCTYPE html>
<html>
<head>
    <title>Extractions Only - Documentation Form</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .form-title { font-weight: bold; margin-bottom: 20px; }
        .section-header { font-style: italic; margin-top: 20px; }
        label { display: block; margin-bottom: 5px; }
        input[type="text"], textarea { width: 100%; }
        .input-field { border: none; border-bottom: 1px solid #000; margin-bottom: 15px; }
        .container { margin: 20px; }
    </style>
</head>
<body>
    <div class="container">
        <div class="form-title">
            EXTRACTIONS ONLY: In event of sample split this sheet represents set 
            <input type="text" class="input-field" name="set_number" style="width: 50px;"> 
            of 
            <input type="text" class="input-field" name="total_sets" style="width: 50px;"> 
            of Special Study #
            <input type="text" class="input-field" name="special_study_number_top" style="width: 100px;">
        </div>

        <div class="form-title">Special Study Documentation Form</div>
        <div class="section-header">Trait Purity Special Studies only</div>

        <label>Special Study #:</label>
        <input type="text" class="input-field" name="special_study_number">

        <label>Number of Plates:</label>
        <input type="text" class="input-field" name="number_of_plates">

        <label>Sample ID Range:</label>
        <input type="text" class="input-field" name="sample_id_range">

        <label>Goal of Study:</label>
        <textarea name="goal_of_study" rows="4" class="input-field"></textarea>

        <div class="section-header">SAMPLE MANAGEMENT PERSONNEL ONLY ABOVE THIS LINE</div>

        <label>In the event of sample split ONLY, new Sample ID Range:</label>
        <input type="text" class="input-field" name="new_sample_id_range_split">

        <label>User (Dropped):</label>
        <input type="text" class="input-field" name="user_dropped">

        <label>Date (Dropped):</label>
        <input type="text" class="input-field" name="date_dropped">

        <label>User (Transferred):</label>
        <input type="text" class="input-field" name="user_transferred">

        <label>Date (Transferred):</label>
        <input type="text" class="input-field" name="date_transferred">

        <label>In the event of sample separation ONLY, new Sample ID Range:</label>
        <input type="text" class="input-field" name="new_sample_id_range_separation">

        <label>Standard Operating Procedure utilized:</label>
        <input type="text" class="input-field" name="standard_operating_procedure">

        <label>Standard Lot #:</label>
        <input type="text" class="input-field" name="standard_lot_number">

        <label>Extraction Buffer:</label>
        <input type="text" class="input-field" name="extraction_buffer">

        <label>Dilution Buffer:</label>
        <input type="text" class="input-field" name="dilution_buffer">

        <label>Liquid transfer machine identification number:</label>
        <input type="text" class="input-field" name="liquid_transfer_machine_id">

        <label>Any changes to procedure:</label>
        <textarea name="changes_to_procedure" rows="4" class="input-field"></textarea>

        <label>Date of Drop Off:</label>
        <input type="text" class="input-field" name="date_of_drop_off">

        <label>Drop Off Location:</label>
        <input type="text" class="input-field" name="drop_off_location">

        <label>Version:</label>
        <input type="text" class="input-field" name="version" value="1.0" readonly>
    </div>
</body>
</html>

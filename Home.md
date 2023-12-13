from flask import Flask, request, render_template, redirect, url_for
import csv
import os

app = Flask(__name__)

# Define the mandatory fields based on your form's input names
mandatory_fields = ['represent_set', 'type', 'special_study_no.', 'special_Study', 'No_of_plates', 
                    'Id_Range', 'Goal_Study', 'new_Id_range', 'user_dropped', 'date_dropped', 
                    'user_transferred', 'date_transferred', 'seperation_Id', 'operating_procedure_utilized', 
                    'standard_lot', 'Extraction_Buffer', 'ext_lot', 'Dilution_Buffer', 'dil_lot', 
                    'machine_identification_number', 'any_Procedure_change', 'date_drop_off', 'drop_off_location']

# Route for handling the form page
@app.route('/', methods=['GET', 'POST'])
def form():
    if request.method == 'POST':
        # Check if all fields are filled
        for field in mandatory_fields:
            if not request.form.get(field):
                # Handle the error as you see fit
                return f'Error: {field} is required', 400

        # Save data to CSV
        if not os.path.exists('data.csv'):
            with open('data.csv', 'w', newline='') as file:
                writer = csv.writer(file)
                writer.writerow(mandatory_fields)

        with open('data.csv', 'a', newline='') as file:
            writer = csv.writer(file)
            writer.writerow([request.form.get(field) for field in mandatory_fields])

        # Redirect or handle submission success
        return redirect(url_for('form'))
    return render_template('form.html')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)

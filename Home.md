from flask import Flask, request, render_template_string
import csv
import os

app = Flask(__name__)

@app.route('/')
def form():
    # Read the HTML form
    with open('form.html', 'r') as file:
        form_html = file.read()
    return render_template_string(form_html)

@app.route('/submit_form', methods=['POST'])
def submit_form():
    if request.method == 'POST':
        data = request.form.to_dict()
        write_to_csv(data)
        return 'Form submitted successfully!'
    else:
        return 'Something went wrong. Try again!'

def write_to_csv(data):
    csv_file_path = 'data.csv'
    file_exists = os.path.isfile(csv_file_path)
    
    with open(csv_file_path, mode='a', newline='') as csv_file:
        fieldnames = data.keys()
        writer = csv.DictWriter(csv_file, fieldnames=fieldnames)
        
        if not file_exists:
            writer.writeheader()  # file doesn't exist yet, write a header
        
        writer.writerow(data)

if __name__ == '__main__':
    app.run(debug=True)

## Guest Segmentation Model

### Business Question
**What are the key guest segments and their traits?**

### Data and Analysis
Data from our survey results were cleaned, engineered with PCA and fitted into k-means.
![k means figure](https://github.com/user-attachments/assets/12ca8fee-f209-492e-8555-7edbef7d1c28)

### Key Insights
The clusters can be explained as such
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
    <table>
        <thead>
            <tr>
                <th>Cluster</th>
                <th>Name</th>
                <th>Description</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>0</td>
                <td><b>All-Rounder</b></td>
                <td>A mix of visitors like families, friends, and solo travelers. Prefers a variety of attractions.</td>
            </tr>
            <tr>
                <td>1</td>
                <td><b>Thrill-Seeking Socialite</b></td>
                <td>Young adults visiting with friends. Prefers roller coasters, shopping, and spontaneous exploration.</td>
            </tr>
            <tr>
                <td>2</td>
                <td><b>Tourist Explorer</b></td>
                <td>Tourists who enjoy mixed experiences and spontaneous navigation.</td>
            </tr>
            <tr>
                <td>3</td>
                <td><b>Family Fun-Seeker</b></td>
                <td>Families with young children and locals. Prefers food, general rides, and holiday visits.</td>
            </tr>
                <td>4</td>
                <td><b>Young Family Planner</b></td>
                <td>Child-focused group, preferring planning, shows, and special events. Visits on public holidays.</td>
            </tr>
            <tr>
                <td>5</td>
                <td><b>Budget-Conscious Adventurer</b></td>
                <td>Young adult locals prioritising cost, weather, and efficiency. Balances spontaneous exploration with queue management.</td>
            </tr>
            <tr>
                <td>6</td>
                <td><b>Event Enthusiast</b></td>
                <td>Tourists who visit for special events and prioritize shows and standard rides. Enjoys weekdays and public holidays.</td>
            </tr>
        </tbody>
    </table>
</body>
</html>

### Business Impact
**_All-Rounder:_** Showcase various features available.  
**_Thrill-Seeking Socialite:_** Promote thrill of exciting rides.  
**_Tourist Explorer:_** Highlight new features and offer discounts.  
**_Family Fun-Seeker:_** Promote visits to parents as family bonding.  
**_Young Family Planner:_** Increase family-friendly facilities e.g. pram-parking spots.  
**_Budget-Conscious Adventurer:_** Cater early-bird sales for large-scale events on social media and in schools.  
**_Event Enthusiast:_** Signage and maps in easy-access areas.
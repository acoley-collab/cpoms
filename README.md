<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>CPOMS Categories Mock-up</title>
<style>
  body { font-family: Arial, sans-serif; font-size: 14px; }
  table { border-collapse: collapse; width: 100%; max-width: 1100px; }
  th, td { border: 1px solid #ccc; padding: 6px 8px; vertical-align: top; }
  th { background: #f2f2f2; }
  .category-row { background: #e9f3ff; font-weight: bold; }
  .child-row.hidden { display: none; }
  .subchild-row.hidden { display: none; }
  label { cursor: pointer; }
</style>
</head>

<body>

<h2>CPOMS Category Mock-up</h2>
<p>Tick a Level A category to expand Level B.<br>
Tick a Level B item to expand Level C.</p>

<table>
<thead>
<tr>
  <th>Level A (Category)</th>
  <th>Level B (Subcategory)</th>
  <th>Level C (Sub-subcategory)</th>
</tr>
</thead>
<tbody>

<!-- ============ ATTENDANCE ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="attendance"> Attendance</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row attendance hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="attendance-plan"> Attendance Plan</label></td>
  <td></td>
</tr>

<tr class="child-row attendance hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="internal-monitor"> Internal Monitoring</label></td>
  <td></td>
</tr>

<!-- ============ BEHAVIOUR ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="behaviour"> Behaviour</label></td>
  <td colspan="2"></td>
</tr>

<!-- Bullying -->
<tr class="child-row behaviour hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="bullying"> Bullying</label></td>
  <td></td>
</tr>

<tr class="subchild-row bullying hidden">
  <td></td><td></td>
  <td><label><input type="checkbox"> Physical</label></td>
</tr>
<tr class="subchild-row bullying hidden">
  <td></td><td></td>
  <td><label><input type="checkbox"> Cyber</label></td>
</tr>
<tr class="subchild-row bullying hidden">
  <td></td><td></td>
  <td><label><input type="checkbox"> Verbal</label></td>
</tr>
<tr class="subchild-row bullying hidden">
  <td></td><td></td>
  <td><label><input type="checkbox"> Social</label></td>
</tr>

<!-- Child on Child -->
<tr class="child-row behaviour hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="coc"> Child on Child (Not bullying)</label></td>
  <td></td>
</tr>

<!-- Serious Misconduct -->
<tr class="child-row behaviour hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="misconduct"> Serious Misconduct</label></td>
  <td></td>
</tr>

<tr class="subchild-row misconduct hidden"><td></td><td></td><td><label><input type="checkbox"> Physical Assault</label></td></tr>
<tr class="subchild-row misconduct hidden"><td></td><td></td><td><label><input type="checkbox"> Fighting</label></td></tr>
<tr class="subchild-row misconduct hidden"><td></td><td></td><td><label><input type="checkbox"> Protected Characteristic Abuse</label></td></tr>
<tr class="subchild-row misconduct hidden"><td></td><td></td><td><label><input type="checkbox"> SVSH</label></td></tr>

<!-- Sexualised Behaviour -->
<tr class="child-row behaviour hidden">
  <td></td>
  <td><label><input type="checkbox" class="toggle-B" data-target="sexbeh"> Sexualised Behaviour</label></td>
  <td></td>
</tr>

<tr class="subchild-row sexbeh hidden"><td></td><td></td><td><label><input type="checkbox"> Brook Traffic Light Consulted</label></td></tr>

<!-- ============ PHYSICAL ADULT INTERVENTION ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="physadult"> Physical Adult Intervention</label></td>
  <td colspan="2"></td>
</tr>
<tr class="child-row physadult hidden"><td></td><td></td><td></td></tr>

<!-- ============ CAUSE FOR CONCERN ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="cfc"> Cause for Concern</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row cfc hidden">
  <td></td><td><label><input type="checkbox" class="toggle-B" data-target="fri"> Friendship Related Issues</label></td><td></td>
</tr>

<tr class="child-row cfc hidden">
  <td></td><td><label><input type="checkbox" class="toggle-B" data-target="emo"> Emotional Related</label></td><td></td>
</tr>

<tr class="child-row cfc hidden">
  <td></td><td><label><input type="checkbox" class="toggle-B" data-target="oos"> Out-of-School</label></td><td></td>
</tr>

<tr class="subchild-row oos hidden"><td></td><td></td><td><label><input type="checkbox"> Behaviour Out of School</label></td></tr>
<tr class="subchild-row oos hidden"><td></td><td></td><td><label><input type="checkbox"> Parental Separation</label></td></tr>
<tr class="subchild-row oos hidden"><td></td><td></td><td><label><input type="checkbox"> Change of Circumstances</label></td></tr>

<tr class="child-row cfc hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="neglect"> Neglect Related</label></td><td></td></tr>
<tr class="child-row cfc hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="physrel"> Physical Related</label></td><td></td></tr>
<tr class="child-row cfc hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="pres"> Presentation / Hygiene</label></td><td></td></tr>

<!-- ============ MEDICAL ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="medical"> Medical</label></td>
  <td colspan="2"></td>
</tr>
<tr class="child-row medical hidden"><td></td><td></td><td></td></tr>

<!-- ============ MENTAL HEALTH & WELLBEING ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="mhwb"> Mental Health and Wellbeing</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="couns"> Counselling</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="anx"> Anxiety</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="bereav"> Bereavement</label></td><td></td></tr>

<tr class="subchild-row anx hidden"><td></td><td></td><td><label><input type="checkbox"> Anxiety Episode</label></td></tr>

<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="dep"> Depression</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="ed"> Eating Disorder</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="sh"> Self Harm</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="sa"> Substance Abuse</label></td><td></td></tr>
<tr class="child-row mhwb hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="st"> Suicidal Thoughts</label></td><td></td></tr>

<!-- ============ SAFEGUARDING CONCERN ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="sg"> Safeguarding Concern</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="careplan"> Care Plan</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="cin"> Child in Need</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="rad"> Radicalisation / Extremism</label></td><td></td></tr>

<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="risk"> Risk Assessment</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="mash"> Advice Sought From MASH</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="ref"> Referral Made</label></td><td></td></tr>

<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="taf"> TAF</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="conf"> Conference</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="cgm"> Core Group Meeting</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="ext"> Contact with External Agency</label></td><td></td></tr>
<tr class="child-row sg hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="cpplan"> CP Plan</label></td><td></td></tr>

<!-- ============ SEND ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="send"> SEND</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row send hidden"><td></td><td><label><input type="checkbox" class="toggle-B" data-target="send-ext"> Contact with External Agency</label></td><td></td></tr>

<!-- ============ SERIOUS INCIDENT LOG ============ -->
<tr class="category-row">
  <td><label><input type="checkbox" class="toggle-A" data-target="sil"> Serious Incident Log</label></td>
  <td colspan="2"></td>
</tr>

<tr class="child-row sil hidden"><td></td><td></td><td></td></tr>

</tbody>
</table>

<script>
// Expand column B when A is ticked
document.querySelectorAll('.toggle-A').forEach(function(chk){
  chk.addEventListener('change', function(){
    let target = chk.dataset.target;
    document.querySelectorAll('.child-row.' + target)
      .forEach(row => row.classList.toggle('hidden', !chk.checked));
  });
});

// Expand column C when B is ticked
document.querySelectorAll('.toggle-B').forEach(function(chk){
  chk.addEventListener('change', function(){
    let target = chk.dataset.target;
    document.querySelectorAll('.subchild-row.' + target)
      .forEach(row => row.classList.toggle('hidden', !chk.checked));
  });
});
</script>

</body>
</html>

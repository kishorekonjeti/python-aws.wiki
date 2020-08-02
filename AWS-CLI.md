<b> Get any property of sanpshot from cli </b>
<pre>
$>aws ec2 describe-snapshots --filters Name=tag:Stack,Values=production --query "Snapshots[*].{ID:SnapshotId,Time:StartTime}"

[
    {
        "ID": "snap-01905322e8dca8541",
        "Time": "2020-08-01T07:08:44.788Z"
    }
]

From output {ID:SnapshotId,Time:StartTime} , ID, Time can be any string which represents a  key and SnapshotId,StartTime must be property name. 
To get all acceptable properties issue the command  <b>aws ec2 describe-snapshots --filters Name=tag:Stack,Values=production </b>


<b> Get list of snapshots created before specified time </b>
 
aws ec2 describe-snapshots --filters Name=owner-id,Values=123456789012 --query "Snapshots[?(StartTime>=`2019-01-01`) && (StartTime<=`2019-12-31`)].[SnapshotId]" --output text
</pre>
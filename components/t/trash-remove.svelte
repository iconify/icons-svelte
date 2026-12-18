<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/agukv5yhq.css';
import '../../css/w/wf5ztgbgt.css';
import '../../css/w/w1bid8bku.css';
import '../../css/v/vzpsneb2q.css';
import '../../css/r/rsyekcowv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="agukv5yhq"/><path class="wf5ztgbgt"/><path class="w1bid8bku"/><path class="vzpsneb2q"/><path class="rsyekcowv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:trash-remove" {...props}></Icon>

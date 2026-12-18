<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/mfhh1yp7i.css';
import '../../css/x/xor8l5kob.css';
import '../../css/d/dm5wjf8hi.css';
import '../../css/o/o0mew_f0m.css';
import '../../css/t/tvx3_bmeb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mfhh1yp7i"/><path class="xor8l5kob"/><path class="dm5wjf8hi"/><path class="o0mew_f0m"/><path class="tvx3_bmeb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:file-spreadsheet" {...props}></Icon>

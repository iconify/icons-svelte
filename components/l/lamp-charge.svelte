<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/w/wh63t9z2w.css';
import '../../css/i/ick8o1b-y.css';
import '../../css/o/ozb0t9vms.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="wh63t9z2w"/><path class="ick8o1b-y"/><path class="ozb0t9vms"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:lamp-charge" {...props}></Icon>

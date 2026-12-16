<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/z2q1vhbwe.css';
import '../../css/u/u6jrgjbul.css';
import '../../css/l/l7v3uobdf.css';
import '../../css/s/s2j4s8a0a.css';
import '../../css/k/k2nb37__c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="z2q1vhbwe"/><path class="u6jrgjbul wm-k"/><path class="l7v3uobdf wm-a"/><path class="s2j4s8a0a wm-k"/><path class="k2nb37__c wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-radar-sketch" {...props}></Icon>

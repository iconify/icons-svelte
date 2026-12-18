<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hjrimdb0k.css';
import '../../css/w/wo4bclb-i.css';
import '../../css/n/nmktrh96o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hjrimdb0k"/><path class="wo4bclb-i"/><path class="nmktrh96o"/><line x1="8" x2="16" y1="10.5" y2="10.5"/><line x1="8" x2="12" y1="14" y2="14"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:calendar-tear-off" {...props}></Icon>

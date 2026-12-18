<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w693t0bff.css';
import '../../css/i/it0gu8i3y.css';
import '../../css/v/v75t4b-ew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w693t0bff"/><line x1="3" x2="21" y1="10" y2="10"/><line x1="8" x2="8" y1="3" y2="7"/><line x1="16" x2="16" y1="3" y2="7"/><path class="it0gu8i3y"/><circle class="v75t4b-ew"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:calendar-pin" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/y/yxeivzb0o.css';
import '../../css/y/ym5dyuy9h.css';
import '../../css/o/opysxtbvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="yxeivzb0o"/><path class="ym5dyuy9h"/><path class="opysxtbvq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:location-pin-add" {...props}></Icon>

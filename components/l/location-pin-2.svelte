<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/a/aa-yxabed.css';
import '../../css/g/ghzmpmbcv.css';
import '../../css/z/zgiwnpbun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="aa-yxabed"/><path class="ghzmpmbcv"/><path class="zgiwnpbun"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:location-pin-2" {...props}></Icon>

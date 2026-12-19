<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/u/u40er6bba.css';
import '../../css/s/s49vyk64v.css';
import '../../css/w/wx1m8_bcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="u40er6bba"/><path class="s49vyk64v"/><path class="wx1m8_bcl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-cross" {...props}></Icon>

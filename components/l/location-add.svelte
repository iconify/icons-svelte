<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/gu46tccid.css';
import '../../css/e/ek-969juw.css';
import '../../css/u/u40er6bba.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="gu46tccid"/><path class="ek-969juw"/><path class="u40er6bba"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:location-add" {...props}></Icon>

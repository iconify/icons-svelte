<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/irr61h__m.css';
import '../../css/d/d0arzbbir.css';
import '../../css/g/gei6d5boq.css';
import '../../css/x/xc3o3npbr.css';
import '../../css/h/hgjoqxj1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="irr61h__m"/><path class="d0arzbbir"/><path class="gei6d5boq"/><path class="xc3o3npbr"/><path class="hgjoqxj1e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:apachejmeter-wordmark" {...props}></Icon>

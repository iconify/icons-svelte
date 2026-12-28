<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezsptdgqi.css';
import '../../css/p/pkm4lv0ip.css';
import '../../css/k/kftombb0r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<defs><linearGradient id="SVGX4rEZcNM" x1="113.81" x2="17.6" y1="23.93" y2="111.31" gradientUnits="userSpaceOnUse"><stop offset="0" class="ezsptdgqi"/><stop offset="1" class="pkm4lv0ip"/></linearGradient></defs><path fill="url(#SVGX4rEZcNM)" class="kftombb0r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:teal" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/slzmi2btm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="slzmi2btm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:ocado" {...props}></Icon>

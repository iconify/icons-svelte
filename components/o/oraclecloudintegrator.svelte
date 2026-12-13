<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qe9p7abfb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="qe9p7abfb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:oraclecloudintegrator" {...props}></Icon>

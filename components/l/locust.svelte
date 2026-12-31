<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mxw674btu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="mxw674btu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:locust" {...props}></Icon>

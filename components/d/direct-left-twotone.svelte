<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-y76tboa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-y76tboa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-left-twotone" {...props}></Icon>

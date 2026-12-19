<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dcbi3rmlb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dcbi3rmlb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-down-twotone" {...props}></Icon>

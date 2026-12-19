<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vmtu2pj7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vmtu2pj7i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eip-group" {...props}></Icon>

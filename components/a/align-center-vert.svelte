<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iul38mbcp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iul38mbcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-center-vert" {...props}></Icon>

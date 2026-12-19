<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vy4e5qkxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vy4e5qkxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-weight" {...props}></Icon>

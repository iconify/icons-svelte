<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r3qy-dv9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r3qy-dv9r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-dashed-branch-down" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zu5729o1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zu5729o1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hexagon-branch-up" {...props}></Icon>

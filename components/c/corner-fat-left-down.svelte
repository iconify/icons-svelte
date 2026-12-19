<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j28_z4rit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j28_z4rit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:corner-fat-left-down" {...props}></Icon>

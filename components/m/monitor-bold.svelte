<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jn4a6bc_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jn4a6bc_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:monitor-bold" {...props}></Icon>

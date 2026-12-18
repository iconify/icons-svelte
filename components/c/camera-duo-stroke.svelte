<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9o9_6bhh.css';
import '../../css/d/didmv4rqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9o9_6bhh"/><path class="didmv4rqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:camera-duo-stroke" {...props}></Icon>

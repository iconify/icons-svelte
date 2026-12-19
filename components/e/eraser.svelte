<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e2uq2dzyj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e2uq2dzyj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:eraser" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wf4m3ccns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wf4m3ccns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hackerearth-logo-filled" {...props}></Icon>

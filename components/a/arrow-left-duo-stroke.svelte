<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lvyfixbeb.css';
import '../../css/i/it90bzuam.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lvyfixbeb"/><path class="it90bzuam"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-left-duo-stroke" {...props}></Icon>

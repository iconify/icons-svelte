<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5ka12e3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i5ka12e3d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flag-triangle-left" {...props}></Icon>

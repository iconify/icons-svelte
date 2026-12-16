<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s2vwsf4zo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s2vwsf4zo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:map-pinned-solid" {...props}></Icon>

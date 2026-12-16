<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n_y2s2g5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n_y2s2g5f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ferris-wheel-solid" {...props}></Icon>

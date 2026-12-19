<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sif83o4yx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sif83o4yx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:superscript" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k4yg2x2gd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k4yg2x2gd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-right" {...props}></Icon>

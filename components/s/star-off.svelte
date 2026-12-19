<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv53um5lf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sv53um5lf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:star-off" {...props}></Icon>

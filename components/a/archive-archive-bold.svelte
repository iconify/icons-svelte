<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x1xwf1-3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x1xwf1-3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-archive-bold" {...props}></Icon>

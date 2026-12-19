<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_o-u1-ih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j_o-u1-ih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chainlink-link-bulk" {...props}></Icon>

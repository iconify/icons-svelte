<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ji_ipccjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ji_ipccjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bag-2-bold" {...props}></Icon>

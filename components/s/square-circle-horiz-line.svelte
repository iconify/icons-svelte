<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/se11hibij.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="se11hibij"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-circle-horiz-line" {...props}></Icon>

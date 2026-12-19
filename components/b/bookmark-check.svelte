<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vq26xbblg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vq26xbblg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bookmark-check" {...props}></Icon>

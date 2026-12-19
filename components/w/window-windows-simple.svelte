<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he55gyb0z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="he55gyb0z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-windows-simple" {...props}></Icon>

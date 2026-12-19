<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/myd48acpy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="myd48acpy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:repeat-simple" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zhifzy27a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zhifzy27a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:headphone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_x79tbyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f_x79tbyo wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cctv-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-g-_pbvt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-g-_pbvt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:3d-printer-dryer" {...props}></Icon>

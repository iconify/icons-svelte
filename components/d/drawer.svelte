<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vdqfr81nc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vdqfr81nc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drawer" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qu2nhqhif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qu2nhqhif"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:justify-content-space-around" {...props}></Icon>

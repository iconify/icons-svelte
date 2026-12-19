<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n0d-8bc5v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n0d-8bc5v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:wifi-off" {...props}></Icon>

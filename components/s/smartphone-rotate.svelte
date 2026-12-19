<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gm0h198wh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gm0h198wh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:smartphone-rotate" {...props}></Icon>

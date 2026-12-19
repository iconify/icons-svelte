<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vm6vtpb4i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vm6vtpb4i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-time" {...props}></Icon>

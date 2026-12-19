<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sumjv6k2m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sumjv6k2m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:switch-square-to-square" {...props}></Icon>

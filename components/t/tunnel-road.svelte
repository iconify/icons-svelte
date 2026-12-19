<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/paak0xbro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="paak0xbro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tunnel-road" {...props}></Icon>

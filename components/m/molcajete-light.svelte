<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/te3mrtbqd.css';
import '../../css/h/hwdf0xbce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="te3mrtbqd"/><path class="hwdf0xbce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:molcajete-light" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fo0xidoqh.css';
import '../../css/w/w5j6-ob7f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fo0xidoqh"/><path class="w5j6-ob7f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:molcajete" {...props}></Icon>

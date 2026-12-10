<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zh_eqkg2c.css';
import '../../css/l/lib832b4t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="zh_eqkg2c"/><path class="lib832b4t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kiosk-satellite-light" {...props}></Icon>

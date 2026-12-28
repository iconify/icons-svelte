<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gy85065lx.css';
import '../../css/p/ph2k5lblk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="gy85065lx"/><path class="ph2k5lblk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cn-1x1" {...props}></Icon>

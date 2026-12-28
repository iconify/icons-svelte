<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dyvvk6u1k.css';
import '../../css/m/m1g5lgbdl.css';
import '../../css/w/wcvjjkbdh.css';
import '../../css/l/lpwqa5bri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="dyvvk6u1k"/><path class="m1g5lgbdl"/><path class="wcvjjkbdh"/><path class="lpwqa5bri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:gw-4x3" {...props}></Icon>

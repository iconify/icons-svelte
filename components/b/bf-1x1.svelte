<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tcwpesbdp.css';
import '../../css/l/lo_ze6xrk.css';
import '../../css/g/g7zpl6y8j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tcwpesbdp"/><path class="lo_ze6xrk"/><path class="g7zpl6y8j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bf-1x1" {...props}></Icon>

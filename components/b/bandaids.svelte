<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pz_vgbbtf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pz_vgbbtf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bandaids" {...props}></Icon>

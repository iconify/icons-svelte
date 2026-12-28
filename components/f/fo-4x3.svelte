<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5vgbcb_s.css';
import '../../css/v/verd89bjs.css';
import '../../css/i/immm6bbzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="y5vgbcb_s"/><path class="verd89bjs"/><path class="immm6bbzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:fo-4x3" {...props}></Icon>

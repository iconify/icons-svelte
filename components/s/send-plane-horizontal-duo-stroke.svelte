<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drfy9kbbg.css';
import '../../css/r/ry_uy78kc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="drfy9kbbg"/><path class="ry_uy78kc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:send-plane-horizontal-duo-stroke" {...props}></Icon>

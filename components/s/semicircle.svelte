<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pi9ay4brw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pi9ay4brw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:semicircle" {...props}></Icon>

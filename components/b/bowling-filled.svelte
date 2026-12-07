<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w15ww4mwx.css';
import '../../css/u/uxuy90b5w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w15ww4mwx"/><path class="uxuy90b5w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bowling-filled" {...props}></Icon>

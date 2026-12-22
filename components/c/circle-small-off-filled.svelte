<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwivdfbcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hwivdfbcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-small-off-filled" {...props}></Icon>

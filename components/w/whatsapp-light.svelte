<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m-uuksb5b.css';
import '../../css/u/ud73-wbfy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":720,"height":720};
const content = `<path class="m-uuksb5b"/><path class="cls-1 ud73-wbfy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:whatsapp-light" {...props}></Icon>

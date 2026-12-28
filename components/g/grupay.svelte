<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mwl296w5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":836,"height":498};
const content = `<path class="mwl296w5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:grupay" {...props}></Icon>

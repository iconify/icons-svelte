<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/phy_g38-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":2279.41,"height":353.7};
const content = `<path class="phy_g38-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:prada" {...props}></Icon>

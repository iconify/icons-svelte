<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/ht_dw17_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":615.286,"height":149.225};
const content = `<path class="ht_dw17_l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:metro-goldwyn-mayer" {...props}></Icon>

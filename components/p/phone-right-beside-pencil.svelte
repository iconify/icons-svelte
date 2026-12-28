<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q8sypn-vt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="q8sypn-vt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:phone-right-beside-pencil" {...props}></Icon>

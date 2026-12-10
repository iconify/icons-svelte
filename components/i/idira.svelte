<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g55f4pmkx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":21,"height":25};
const content = `<path class="g55f4pmkx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:idira" {...props}></Icon>

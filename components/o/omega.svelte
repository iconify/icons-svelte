<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/edgrk9bsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":254,"height":135};
const content = `<path class="edgrk9bsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:omega" {...props}></Icon>

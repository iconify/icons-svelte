<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3g34acik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="l3g34acik"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:svg-wordmark" {...props}></Icon>

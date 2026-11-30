<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xj89fg-ll.css';
import '../../css/a/aiktpkdyu.css';
import '../../css/e/e5pewabxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="xj89fg-ll"/><path class="aiktpkdyu"/><path class="e5pewabxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:cohere" {...props}></Icon>

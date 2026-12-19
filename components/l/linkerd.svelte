<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a-2-l-9my.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="a-2-l-9my"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:linkerd" {...props}></Icon>

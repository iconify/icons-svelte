<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4svoxb-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":728.713,"height":190.5};
const content = `<path class="a4svoxb-c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:grupo-televisa" {...props}></Icon>

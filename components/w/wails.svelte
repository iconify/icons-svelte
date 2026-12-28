<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-wwtgb_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="x-wwtgb_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:wails" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ziw4tibee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ziw4tibee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:remixide" {...props}></Icon>

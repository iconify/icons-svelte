<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx-4mdbxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="sx-4mdbxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:cubase" {...props}></Icon>

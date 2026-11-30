<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4sf894uj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="h4sf894uj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:wireshark" {...props}></Icon>

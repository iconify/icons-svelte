<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vjm3-21js.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vjm3-21js"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:teal" {...props}></Icon>

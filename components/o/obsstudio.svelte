<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ljru150se.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ljru150se"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:obsstudio" {...props}></Icon>

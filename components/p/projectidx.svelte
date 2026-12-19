<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ef_hi4bnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="ef_hi4bnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:projectidx" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a4ectw1gh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="a4ectw1gh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:riscv" {...props}></Icon>

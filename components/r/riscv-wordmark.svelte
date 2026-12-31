<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqstv9b5d.css';
import '../../css/o/on87yvvoq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="cqstv9b5d"/><path class="on87yvvoq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:riscv-wordmark" {...props}></Icon>

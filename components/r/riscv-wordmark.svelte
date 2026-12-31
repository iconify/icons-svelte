<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c1n2s3ake.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="c1n2s3ake"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:riscv-wordmark" {...props}></Icon>

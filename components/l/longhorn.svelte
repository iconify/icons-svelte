<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0n9iqg-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="k0n9iqg-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:longhorn" {...props}></Icon>

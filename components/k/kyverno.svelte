<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vlh1-vb1d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vlh1-vb1d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:kyverno" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lq_0o8qhd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="lq_0o8qhd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:knative" {...props}></Icon>

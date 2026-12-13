<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rp2lj7ism.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="rp2lj7ism"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-runtime" {...props}></Icon>

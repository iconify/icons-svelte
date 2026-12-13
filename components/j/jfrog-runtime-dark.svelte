<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lsf4b_bnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="lsf4b_bnt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-runtime-dark" {...props}></Icon>

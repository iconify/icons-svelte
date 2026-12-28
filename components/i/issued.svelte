<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/exiknq9cn.css';
import '../../css/x/x9bpue5os.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<rect class="exiknq9cn"/><path class="x9bpue5os"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:issued" {...props}></Icon>

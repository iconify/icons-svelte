<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qlqc-wb2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="qlqc-wb2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-xray" {...props}></Icon>

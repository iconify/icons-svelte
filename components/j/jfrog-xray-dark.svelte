<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x5mm5q45l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="x5mm5q45l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-xray-dark" {...props}></Icon>

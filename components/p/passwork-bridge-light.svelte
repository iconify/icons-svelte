<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anhbg0brz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="anhbg0brz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:passwork-bridge-light" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uicpcnigd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="uicpcnigd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:open-ondemand-light" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/drvr1gyia.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="drvr1gyia"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-connect-light" {...props}></Icon>

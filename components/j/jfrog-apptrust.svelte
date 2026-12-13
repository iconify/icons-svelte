<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5h_-9bos.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f5h_-9bos"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-apptrust" {...props}></Icon>

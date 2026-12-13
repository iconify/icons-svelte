<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/emq7qvbyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="emq7qvbyq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-apptrust-dark" {...props}></Icon>

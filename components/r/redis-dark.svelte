<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5ed8oixm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="f5ed8oixm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:redis-dark" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jk0dzobki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jk0dzobki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:bytesized-hosting-dark" {...props}></Icon>

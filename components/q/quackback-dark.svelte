<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3j0k0bff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="l3j0k0bff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:quackback-dark" {...props}></Icon>

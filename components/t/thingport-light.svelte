<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uue8rjbwb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="uue8rjbwb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:thingport-light" {...props}></Icon>

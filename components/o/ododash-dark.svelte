<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mu3keybqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="mu3keybqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:ododash-dark" {...props}></Icon>

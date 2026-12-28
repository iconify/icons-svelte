<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ieyn-bn4v.css';
import '../../css/f/ftre8kjbt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ieyn-bn4v"/><path class="ftre8kjbt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:eu-1x1" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vhcyn02em.css';
import '../../css/b/bhun4bgzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="vhcyn02em"/><path class="bhun4bgzi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:cn-4x3" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t1w44ex1n.css';
import '../../css/h/hflwysb6i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="t1w44ex1n"/><path class="hflwysb6i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mailcheap-dark" {...props}></Icon>

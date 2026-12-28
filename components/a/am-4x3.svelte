<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/puxqgacyo.css';
import '../../css/n/nt6lb4a0w.css';
import '../../css/v/vuq4s9bmc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="puxqgacyo"/><path class="nt6lb4a0w"/><path class="vuq4s9bmc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:am-4x3" {...props}></Icon>

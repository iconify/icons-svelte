<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uav61m6av.css';
import '../../css/q/qexenccpi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="uav61m6av"/><path class="qexenccpi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:pk-4x3" {...props}></Icon>

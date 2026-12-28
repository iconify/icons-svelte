<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wx93awbad.css';
import '../../css/j/j9cq07bii.css';
import '../../css/d/dfqtc1n2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="wx93awbad"/><path class="j9cq07bii"/><path class="dfqtc1n2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bf-4x3" {...props}></Icon>

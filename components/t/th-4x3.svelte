<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t7-r9z9ov.css';
import '../../css/h/hq0ltsbgj.css';
import '../../css/y/ylww9rm1d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="t7-r9z9ov"/><path class="hq0ltsbgj"/><path class="ylww9rm1d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:th-4x3" {...props}></Icon>

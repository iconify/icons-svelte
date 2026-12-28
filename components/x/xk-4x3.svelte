<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gw-e0abnw.css';
import '../../css/e/ecq4vabtu.css';
import '../../css/r/ru6ug2bwu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="gw-e0abnw"/><path class="ecq4vabtu"/><path class="ru6ug2bwu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:xk-4x3" {...props}></Icon>

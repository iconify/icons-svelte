<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/t/tn240bczk.css';
import '../../css/q/q1guv6bud.css';
import '../../css/r/r0sutxx_a.css';
import '../../css/u/uy98x0xts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="tn240bczk wm-shadow"/><path class="q1guv6bud wm-shadow"/><path class="r0sutxx_a"/><path class="uy98x0xts"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:switch-camera" {...props}></Icon>

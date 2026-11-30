<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/so7639bqv.css';
import '../../css/q/qrf-xln3k.css';
import '../../css/o/o8uz3xbqw.css';
import '../../css/u/uado-acbr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="so7639bqv"/><path class="qrf-xln3k"/><path class="o8uz3xbqw"/><path class="uado-acbr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-down-exit-duotone" {...props}></Icon>

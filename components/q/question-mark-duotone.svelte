<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/auv7fmbwj.css';
import '../../css/t/ti6wvubrh.css';
import '../../css/s/s7ots3him.css';
import '../../css/y/y8m2fyrdd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="auv7fmbwj"/><path class="ti6wvubrh"/><path class="s7ots3him"/><path class="y8m2fyrdd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:question-mark-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jmjk_-bis.css';
import '../../css/u/uw5oopbyc.css';
import '../../css/t/tthwrtzkx.css';
import '../../css/o/o54lkeb5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jmjk_-bis"/><path class="uw5oopbyc"/><path class="tthwrtzkx"/><path class="o54lkeb5t"/><path class="jmjk_-bis"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:images-duotone" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dhic9hbuq.css';
import '../../css/s/szx5i3qoh.css';
import '../../css/w/wd5c3hbyf.css';
import '../../css/v/v-h7bx_fn.css';
import '../../css/w/wco-1ubgf.css';
import '../../css/a/anw9-17dm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dhic9hbuq"/><path class="szx5i3qoh"/><path class="wd5c3hbyf"/><path class="v-h7bx_fn"/><path class="wco-1ubgf"/><path class="anw9-17dm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dog-duotone" {...props}></Icon>

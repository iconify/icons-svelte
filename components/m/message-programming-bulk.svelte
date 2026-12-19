<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h_gvkxb9b.css';
import '../../css/r/ru7br-bng.css';
import '../../css/e/epxsaqbmt.css';
import '../../css/g/gpz7hmiqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h_gvkxb9b"/><path class="ru7br-bng"/><path class="epxsaqbmt"/><path class="gpz7hmiqf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-programming-bulk" {...props}></Icon>

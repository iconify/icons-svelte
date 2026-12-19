<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ahtgfpzda.css';
import '../../css/g/g6iguh9sm.css';
import '../../css/q/qvornybxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ahtgfpzda"/><path class="g6iguh9sm"/><path class="qvornybxt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:be-bulk" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h8b-kxbfw.css';
import '../../css/n/nef8fbb4i.css';
import '../../css/q/qd1bvo_9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h8b-kxbfw"/><path class="nef8fbb4i"/><path class="qd1bvo_9m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-favorite-outline" {...props}></Icon>

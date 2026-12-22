<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/k/k960nkfyr.css';
import '../../css/j/j26kxsbck.css';
import '../../css/u/u5sprub7r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="k960nkfyr"/><path class="j26kxsbck"/><path class="u5sprub7r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:file-image" {...props}></Icon>

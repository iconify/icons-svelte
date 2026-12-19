<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/nphye9j3p.css';
import '../../css/d/defn0tzoq.css';
import '../../css/a/ae0w77bjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nphye9j3p"/><path class="defn0tzoq"/><path class="ae0w77bjb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:warning-2-outline" {...props}></Icon>

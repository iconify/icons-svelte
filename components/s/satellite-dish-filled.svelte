<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/u5p5c5b1u.css';
import '../../css/j/j9sz1-bat.css';
import '../../css/y/y3t315bqk.css';
import '../../css/t/terjuc6jb.css';
import '../../css/h/hmvdk3b8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="u5p5c5b1u"/><path class="j9sz1-bat"/><path class="y3t315bqk"/><path class="terjuc6jb"/><path class="hmvdk3b8i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:satellite-dish-filled" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jx-yy7bpl.css';
import '../../css/g/gz2mdkb6u.css';
import '../../css/c/ceok48bni.css';
import '../../css/g/g5jkaiaup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jx-yy7bpl"/><path class="gz2mdkb6u"/><path class="ceok48bni"/><path class="g5jkaiaup"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-play-bold" {...props}></Icon>

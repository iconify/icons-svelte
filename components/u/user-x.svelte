<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/g/gv14qwcnk.css';
import '../../css/e/ecwqfe6lm.css';
import '../../css/c/c4reupfti.css';
import '../../css/j/jucztcb7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="gv14qwcnk"/><path class="ecwqfe6lm"/><path class="c4reupfti"/><path class="jucztcb7q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:user-x" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/l/lyormur1v.css';
import '../../css/u/u5u04w3ms.css';
import '../../css/v/v8ux2nukm.css';
import '../../css/j/jshrkob6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="lyormur1v wm-deco"/><path class="u5u04w3ms wm-deco"/><path class="v8ux2nukm wm-deco"/><path class="jshrkob6u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pretzel-blueprint" {...props}></Icon>

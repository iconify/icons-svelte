<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/b/bb9grkbya.css';
import '../../css/l/ldcbbnbjk.css';
import '../../css/n/neyu_d6ni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bb9grkbya"/><path class="ldcbbnbjk"/><path class="neyu_d6ni"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:triangle-alert" {...props}></Icon>

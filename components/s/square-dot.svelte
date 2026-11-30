<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/eozz8yb6f.css';
import '../../css/r/rl0qqfcde.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="eozz8yb6f"/><path class="rl0qqfcde"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:square-dot" {...props}></Icon>

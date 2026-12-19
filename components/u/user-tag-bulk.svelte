<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d6y8hmb8k.css';
import '../../css/e/enqswkb7u.css';
import '../../css/p/p76376o9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d6y8hmb8k"/><path class="enqswkb7u"/><path class="p76376o9q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-tag-bulk" {...props}></Icon>

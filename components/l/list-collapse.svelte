<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/p/p_zhnmbtw.css';
import '../../css/l/lepej5b6x.css';
import '../../css/o/ojh2hyp8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="p_zhnmbtw wm-shadow"/><path class="lepej5b6x wm-shadow"/><path class="ojh2hyp8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:list-collapse" {...props}></Icon>

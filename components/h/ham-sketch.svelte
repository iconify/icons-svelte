<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/efyu_he6z.css';
import '../../css/e/eh87sfbgf.css';
import '../../css/j/ji3e0jf0f.css';
import '../../css/v/vo7vwbblf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="efyu_he6z"/><path class="eh87sfbgf wm-a"/><path class="ji3e0jf0f wm-k"/><path class="vo7vwbblf wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ham-sketch" {...props}></Icon>

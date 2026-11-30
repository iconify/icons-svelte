<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xd5kflbch.css';
import '../../css/g/ger_gdbcc.css';
import '../../css/x/x-258nbhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xd5kflbch"/><path class="ger_gdbcc"/><path class="x-258nbhs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-unread" {...props}></Icon>

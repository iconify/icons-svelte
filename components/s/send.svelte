<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/t/t2aje9b5h.css';
import '../../css/t/toe29gbun.css';
import '../../css/w/w_njr_bfp.css';
import '../../css/a/aiw7wdcmy.css';
import '../../css/i/ih64bwl1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="t2aje9b5h wm-shadow"/><path class="toe29gbun wm-shadow"/><path class="w_njr_bfp"/><path class="aiw7wdcmy"/><path class="ih64bwl1e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:send" {...props}></Icon>

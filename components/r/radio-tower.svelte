<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/p/pg1jqrbja.css';
import '../../css/i/iq00-pb-b.css';
import '../../css/g/gb1uyabqo.css';
import '../../css/b/buv_e2bwc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pg1jqrbja"/><path class="iq00-pb-b"/><path class="gb1uyabqo"/><path class="buv_e2bwc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:radio-tower" {...props}></Icon>

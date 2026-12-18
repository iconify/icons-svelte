<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/p/pc2n71bss.css';
import '../../css/v/vi1-mo6xt.css';
import '../../css/b/bo4dp42ta.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="pc2n71bss"/><path class="vi1-mo6xt"/><path class="bo4dp42ta"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:banknote" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/x/x4lm6um3l.css';
import '../../css/c/cf3uzcrzx.css';
import '../../css/u/u7wa-qbyl.css';
import '../../css/b/bkp7q4bak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="wm-deco x4lm6um3l"/><path class="cf3uzcrzx wm-deco"/><path class="u7wa-qbyl wm-k"/><path class="bkp7q4bak wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:layout-panel-left-blueprint" {...props}></Icon>

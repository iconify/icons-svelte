<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/l/l386-pjui.css';
import '../../css/k/kjcsnsbyq.css';
import '../../css/c/cyq64fbts.css';
import '../../css/x/xrobvhbst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="l386-pjui"/><path class="kjcsnsbyq wm-k"/><path class="cyq64fbts wm-k"/><path class="wm-a xrobvhbst"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:gift-stack-sketch" {...props}></Icon>

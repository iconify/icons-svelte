<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/ltskesbhg.css';
import '../../css/w/ws5br3b9y.css';
import '../../css/w/wu65xvbhm.css';
import '../../css/b/bbd8kbchh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ltskesbhg"/><path class="ws5br3b9y"/><path class="wu65xvbhm"/><path class="bbd8kbchh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shopping-cart-check" {...props}></Icon>

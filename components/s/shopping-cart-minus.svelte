<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/zy6d6hgnd.css';
import '../../css/e/elv514b6k.css';
import '../../css/w/wu65xvbhm.css';
import '../../css/l/lxln79w7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zy6d6hgnd"/><path class="elv514b6k"/><path class="wu65xvbhm"/><path class="lxln79w7n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shopping-cart-minus" {...props}></Icon>

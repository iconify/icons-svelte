<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/z/zy6d6hgnd.css';
import '../../css/o/oomkjpbhb.css';
import '../../css/w/wu65xvbhm.css';
import '../../css/v/vvden3jvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="zy6d6hgnd"/><path class="oomkjpbhb"/><path class="wu65xvbhm"/><path class="vvden3jvl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:shopping-cart-plus" {...props}></Icon>

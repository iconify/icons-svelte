<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xgfh04b0u.css';
import '../../css/f/fvp0h1bsk.css';
import '../../css/a/anz-wubpg.css';
import '../../css/a/ain1tnbxt.css';
import '../../css/s/sy7kpcbuo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xgfh04b0u"/><path class="fvp0h1bsk wm-s"/><path class="anz-wubpg wm-s"/><path class="ain1tnbxt"/><path class="sy7kpcbuo wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:image-minus-duo" {...props}></Icon>

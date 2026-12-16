<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/r/rpljzbkci.css';
import '../../css/d/d1r58nbix.css';
import '../../css/m/mylhcvbyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="rpljzbkci wm-shadow"/><path class="d1r58nbix wm-shadow"/><path class="mylhcvbyp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:qr-code" {...props}></Icon>
